# Cothority and Onet tutorial

Onet is a library for simulating and deploying decentralized and distributed
cryptographic protocols. It is used by the cothority-project and other, private projects.

[Onet official repository](https://github.com/dedis/onet)
[Cothority official repository](https://github.com/dedis/cothority)

## Terminology

Onet has many concepts and components which are descibed below:

- Server members of the Onet are called Nodes. They are started by the
Cothority app from the cothority-repository.
- Services are run by nodes. They can keep a persistant state and
be restrted if the node crashes. The services can initiate or join protocols.
- Protocols are an exchange of messages started by a service and joined by the
others.
- Apps are the end-user programs that communicate with the
services to initiate actions (such as requesting node status for the status app).

## Example: the template app

The template app is very simple and is a good starting point to enter the details
of the library.

### The test

As we do pre-test-driven development in DEDIS, we propose you start with writing the
integration-test in a bash-file that reflects what you really want to do with the app.

The beginning of the file holds definitions of variables, for testing out we propose
you uncomment the following one to:

```
STATICDIR=test
```

This will create the app in a directory `test` and allow for changing the bash-
file without having to recompile. Looking at `test.sh`, you see the `main`-function:

```
main(){
    startTest
    build
    test Build
    test Time
    test Count
    stopTest
}
```

The most important lines here are the `test .*`-lines that indicate what tests
to run. `test Build` first sets up the environment, then calls the function 
`testBuild` and finally cleans up - mostly killing the `cothority`- and app-binary.
If the app needs setup- and configuration-steps, those should be tested first,
then the actual function.

Here is a good place to think about your app and reflect how a user should interact
with it. If it is difficult to write this integration-test for your app, probably
a user will also have difficulties with your app. So keep it simple and clear!

Let's look at the `testTime`-function:

```
testTime(){
    testFail runTmpl time
    testOK runTmpl time group.toml
    testGrep Time runTmpl main group.toml
}
```

First we check that the app fails when asked to report the `time` without a
group.toml-file. `testFail` runs the command and checks that the exit-code is
different from `0`. In BASH-language, an exit-code of `0` is `success`, which is
different behaviour than in C, where `0` often means `false`.

Then we check that the app runs when given a group.toml-file using `testOK`. 

Finally we check that the binary returns a `Time`-string when asked about the
time.

### The app

First look at the `app.go` file in the base-directory of `cothority_template`. 
It defines a command-line interface that accepts a debug level. There are two 
commands:

* `time` - measures the time needed to contact all nodes in a tree
* `count` - returns how many requests have been made so far

Both commands take as an argument the group-definition file that defines which nodes
to contact.

We use [Cli](https://github.com/urfave/cli) to define the different commands. 
In this template, a standard-flag of `-d` is added that takes a debug-level 
to change the output of our app during debugging. If you need more commands, 
you can simply add more of the `Name`/`Action`. More options are available on
the https://github.com/urfave/cli github.

```go
func main() {
	app := cli.NewApp()
	...
	app.Commands = []cli.Command{
		{
			Name:      "time",
			Action:    cmdTime,
		},
		{
			Name:      "counter",
			Action:    cmdCounter,
		},
	}
	...
	app.Run(os.Args)
}
```

#### The command

The `cmdTime` and `cmdCounter` are very similar, so let's look at one, the `cmdTime`:

```
// Returns the time needed to contact all nodes.
func cmdTime(c *cli.Context) error {
	log.Info("Time command")
	roster := readGroup(c)
	client := template.NewClient()
	resp, err := client.Clock(roster)
	if err != nil {
		log.Fatal("When asking the time:", err)
	}
	log.Infof("Children: %d - Time spent: %f", resp.Children, resp.Time)
	return nil
}
```


### The service

The code of the time service is located in the `services` folder. There
are two files: `service.go` that defines the service and `api.go` that provides an
API to be used by the client.

We now look at the `service.go` file.
When creating a service we must register it in the Onet library in the `init`
function by giving it a name and an instantiation function. Note that we can
also define and register structs for messages sent through the network.
When the node  is started (by the cothorityd app, remember ?) it will
automatically launch the service.

```go
// Name is the name to refer to the Template service from another
// package.
const Name = "Template"

func init() {
	onet.RegisterNewService(Name, newService)
}

// Service is our template-service
type Service struct {
	// We need to embed the ServiceProcessor, so that incoming messages
	// are correctly handled.
	*onet.ServiceProcessor
	path string
	// Count holds the number of calls to 'ClockRequest'
	Count int
}
```

The instanciation function `newService` creates an instance of the `Service`
struct. It contains a ServiceProcessor which is the Onet component that handles
incoming messages, and registers the messages of type `ClockRequest` and
`CountRequest` which are handled in the homonym function by returning the time spent
and counter using helper function from the Onet.

```go
// ClockRequest starts a template-protocol and returns the run-time.
func (s *Service) ClockRequest(req *ClockRequest) (network.Body, onet.ClientError) {
	s.Count++
	tree := req.Roster.GenerateBinaryTree()
	pi, err := s.CreateProtocolOnet(template.Name, tree)
	if err != nil {
		return nil, onet.NewClientError(err)
	}
	start := time.Now()
	pi.Start()
	resp := &ClockResponse{
		Children: <-pi.(*template.ProtocolTemplate).ChildCount,
	}
	resp.Time = time.Now().Sub(start).Seconds()
	return resp, nil
}

// CountRequest returns the number of instantiations of the protocol.
func (s *Service) CountRequest(req *CountRequest) (network.Body, onet.ClientError) {
	return &CountResponse{s.Count}, nil
}

// newTemplate receives the context and a path where it can write its
// configuration, if desired. As we don't know when the service will exit,
// we need to save the configuration on our own from time to time.
func newService(c *onet.Context, path string) onet.Service {
	s := &Service{
		ServiceProcessor: onet.NewServiceProcessor(c),
		path:             path,
	}
	if err := s.RegisterHandlers(s.ClockRequest, s.CountRequest); err != nil {
		log.ErrFatal(err, "Couldn't register messages")
	}
	return s
}
```

The `api.go` file simply provides functions to the client app to communicate
with the Cothority nodes. It does not use any of the code from the template service
but uses the Onet library helpers.

One important thing to note is the fact that usually the API will be called
from a binary that is different from the service. So the API does not have
direct access to the service-variables, but only through the `SendProtobuf`
method from Onet:

```
// Clock will return the time in seconds it took to run the protocol.
func (c *Client) Clock(r *onet.Roster) (*ClockResponse, onet.ClientError) {
	dst := r.RandomServerIdentity()
	log.Lvl4("Sending message to", dst)
	reply := &CountResponse{}
	err := c.SendProtobuf(dst, &ClockRequest{r}, reply)
	if err != nil {
		return time.Duration(0), err
	}
	return reply, nil
}
```

This api-handler takes a random-identity from the given roster (which is a list
of server-identities), then sends a `ClockRequest` to it. The reply is given as
an argument to `SendProtobuf`, so that it can be correctly unmarshaled by Onet
and returned.

### Running it

The easiest way to run the status app is to use the `test.sh` script.

However we will describe how to do it manually to familiarize with the different
components of Cothority.

First we will create and run a few Cothority nodes. To do so download the
cothorityd app:

```bash
go get -u github.com/dedis/cothority/app/cothorityd
```

To run it type

```bash
$GOPATH/bin/cothorityd
```

or simply `cothorityd` if `$GOPATH/bin` is in your `PATH` (assumed from here for
  simplicity).

Let us now create the configuration files for three Cothority nodes. Create a
folder somewhere on your disk to contian the files, for example
`/home/user/cothority`. Now run

```bash
cothorityd setup
```

to interactively configure a node. Do it three times with a different port and
a different subfolder for each node, for example

```
127.0.0.1:6789
127.0.0.1:6790
127.0.0.1:6791
```

as addresses and

```
/home/user/cothority/node1
/home/user/cothority/node2
/home/user/cothority/node3
```

as config folders. We can now create a node list by concatenating the content
of the `group.toml` file in each node's config directory. This gives something
similar (the public keys are different) to

```
Description = "Description of your cothority roster"

[[servers]]
  Addresses = ["127.0.0.1:6789"]
  Public = "FE5TAbqvBF4FkNu15Uuw72CGTgZEA8oSgQm11yi/cpo="
  Description = "Description of your server"

[[servers]]
  Addresses = ["127.0.0.1:6790"]
  Public = "9b4bw2wu8FhmFBQIwF7x+BtD8OAbZ8PCNy2jiiD7+nw="
  Description = "Description of your server"

[[servers]]
  Addresses = ["127.0.0.1:6791"]
  Public = "xyMFKM4kiyLqYqfU6o5ZvSix/kmL447KXaQ8nwsp8ts="
  Description = "Description of your server"
```

Save this list in a file called `group.toml` in the `app/status` folder.
It will be read by the status app to reach the nodes.

We are now ready to start the cothority nodes ! To do so run

```
cothorityd -c /home/user/cothority/node1
cothorityd -c /home/user/cothority/node2
cothorityd -c /home/user/cothority/node3
```

Finally we are able to run the status client from the `app/status` folder:

```
go run status.go
```

which should produce an output similar to

```
Reading From File
[Available_Services: CoSi,Guard,Identity,Skipchain,Status
 Connections: 127.0.0.1:49800
127.0.0.1:49812
 Host: 127.0.0.1:6789
 Packets_Received: 206
 Packets_Sent: 168
 Total: 2
]
[Available_Services: CoSi,Guard,Identity,Skipchain,Status
 Connections: 127.0.0.1:47396
127.0.0.1:47384
 Host: 127.0.0.1:6790
 Packets_Received: 206
 Packets_Sent: 168
 Total: 2
]
[Available_Services: CoSi,Guard,Identity,Skipchain,Status
 Connections: 127.0.0.1:33826
127.0.0.1:33836
 Host: 127.0.0.1:6791
 Packets_Received: 206
 Packets_Sent: 168
 Total: 2
]
```

## Example: the example protocol

The status app does not make use of protocols. However the Cothority project
provides an example protocol to get familiar with the process of creating
them. A detailed tutorial can be found
[here](https://github.com/dedis/cothority_template/wiki/Creating-a-New-Protocol).

# Thanks

Big thanks to Matthieu Girod for writing this text