# Cothority and SDA tutorial

Cothority is a framework for simulating and deploying decentralized and distributed
cryptographic protocols.

[Cothority official repository](https://github.com/dedis/cothority)

## Terminology

Cothority has many concepts and components which are descibed below:

- Server members of the Cothority are called Nodes. They are started by the
Cothorityd app that is available in `app/cothorityd`.
- Services are run by cothority nodes. They can keep a persistant state and
be restrted if the node crashes. The services can initiate or join protocols.
- Protocols are an exchange of messages started by a service and joined by the
others.
- Apps are the end-user programs that communicate the the cothority
services to initiate actions (such as requesting node status for the status app).

## Example: the status app

The status app is very simple and is a good starting point to enter the details
of the framework.

### The app

First look at the `app/status/status.go` file. It defines a command-line interface
that accepts a debug level and a path to the configuration file as arguments. The
program then executes the `network` function which reads the configuration file
containing the list of nodes to contact and then uses the status service's API
to retrieve the status of the other nodes.

```go
func main() {
	app := cli.NewApp()
	app.Name = "Status"
	app.Usage = "Get and print status of all servers of a file."
    ...
	app.Action = func(c *cli.Context) error {
		return network(c)
	}
}

func network(c *cli.Context) error {
	groupToml := c.GlobalString("g")
	el, err := readGroup(groupToml)
	cl := status.NewClient()
	for i := 0; i < len(el.List); i++ {
		sr, _ := cl.GetStatus(el.List[i])
        // printConn prints server Status on stdout
		printConn(sr)
	}
	return nil
}
```

### The service

The code of the status service is located in the `services/status` folder. There
are two files: `status.go` that defines the service and `api.go` that provides an
API to be used by the client.

We now look at the `status.go` file.
When creating a service we must register it in the SDA framework in the `init`
function by giving it a name and an instanciation function. Note that we can
also define and register structs for messages sent through the network.
When the node  is started (by the cothorityd app, remember ?) it will
automatically launch the service.

```go
const ServiceName = "Status"

// Request is what the Status service is expected to receive from clients.
type Request struct{}

// Response is what the Status service will reply to clients.
type Response struct {
	Msg map[string]sda.Status
}

func init() {
	sda.RegisterNewService(ServiceName, newStatService)
	network.RegisterPacketType(&Request{})
	network.RegisterPacketType(&Response{})
}
```

The instanciation function `newStatService` creates an instance of the `Stat`
struct. It contains a ServiceProcessor which is the SDA component that handles
incoming messages, and registers the messages of type `Request` which are
handled in the homonym function by returning the node status
using a helper function from the SDA.

```go
// Stat is the service that returns the status reports of all services running on a server.
type Stat struct {
	*sda.ServiceProcessor
	path string
}

// Request treats external request to this service.
func (st *Stat) Request(si *network.ServerIdentity, req *Request) (network.Body, error) {
	return &Response{st.Context.ReportStatus()}, nil
}

// newStatService creates a new service that is built for Status
func newStatService(c *sda.Context, path string) sda.Service {
	s := &Stat{
		ServiceProcessor: sda.NewServiceProcessor(c),
		path:             path,
	}
	err := s.RegisterMessage(s.Request)
    ...
	return s
}
```

Finally we must define the NewProtocol
function to conform to the service interface even if the status service does not
use protocols.

```go
func (st *Stat) NewProtocol(tn *sda.TreeNodeInstance, conf *sda.GenericConfig) (sda.ProtocolInstance, error) {
	return nil, nil
}
```

The `api.go` file simply provides functions to the client app to communicate
with the Cothority nodes. It does not use any of the code from the status service
but uses the SDA frmaework helpers.

```go
type Client struct {
	*sda.Client
}

// NewClient makes a new Client
func NewClient() *Client {
	return &Client{Client: sda.NewClient(ServiceName)}
}

// GetStatus Sends requests to all other members of network and creates client
func (c *Client) GetStatus(dst *network.ServerIdentity) (*Response, error) {
	ServiceReq := &Request{}
	// Send request to all entities in the network
	reply, err := c.Send(dst, ServiceReq)
	if e := sda.ErrMsg(reply, err); e != nil {
		return nil, e
	}
	sr, ok := reply.Msg.(Response)
	if !ok {
		return nil, errors.New("Wrong return type")
	}
	return &sr, nil
}
```

### Running it

The easiest way to run the status app is to use the `test_status.sh` script in
the `app` folder.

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
[here](https://github.com/lbarman/prifi_dev/wiki/SDA:-Creating-a-New-Protocol).

## Template

The Cothority team provides a
[template](https://github.com/dedis/cothority_template) app to easily start
developing your own.

# Thanks

Big thanks to Matthieu Girod for writing this text