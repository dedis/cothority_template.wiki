# Creating a new app

To build a new app for the SDA framework, you can clone 
[cothority_template](https://github.com/dedis/cothority_template) into your own folder. To give it a new
name, the most simple way is to use the github-import-function: https://github.com/new/import -
then give https://github.com/dedis/cothority_template as the 'old repository URL' and
enter a new name, here we do a `my_new_app`. Once it's imported, you can clone it
to your computer:

```
mkdir -p $GOPATH/src/github/my_github_login
cd $GOPATH/src/github/my_github_login
git clone https://github.com/my_github_login my_new_app
cd my_new_app
./adjust_paths
git commit -am "cloned from DEDIS"
git push
```

The SDA protocol for the PriFi project is located in this repository and not in the Cothority repository. It is now in the `prifi-sda-wrapper` folder and will be ported in `sda/protocols` with some moifications to be able to run it from a service instead of a simulation.

For the example protocol `ExampleHandlers`, there is a folder `handlers` in the Cothority repository which contains the files `example.go` and `simulation.go` as well as some additional files called `example_test.go`, `struct.go`, and `doc.go`. Every file in the folder starts with the header `package handler` and includes `"github.com/dedis/cothority/sda"`.

## Protocol

First, register the protocol's name and initializing function with SDA in the `init` function:

```go
func init() {

    ...
    sda.ProtocolRegisterName("ExampleHandlers", NewExampleHandlers)
}
```

Then, define a main protocol struct that implements the `sda.TreeNodeInstance` interface:

```go
type ProtocolExampleHandlers struct {

  *sda.TreeNodeInstance
  ...
}
```

Next, define the function that generates a new protocol instance. In this function, you may also register channels and handlers and set up nodes.

```go
func NewExampleHandlers(n *sda.TreeNodeInstance) (sda.ProtocolInstance, error) {

    ExampleHandlers := &ProtocolExampleHandlers{
        TreeNodeInstance: n,
        ...
    }

    ...
    return ExampleHandlers, nil
}
```

You may also include the `Setup` function and any other functions necessary for the protocol.

Finally, define the `Start` function that will initiate the protocol instance:

```go
func (p *ProtocolExampleHandlers) Start() error {...}
```

## Simulation

The structure of the simulation file is quite similar to that of the protocol file.

First, register the protocol simulation with SDA in the `init` function:

```go
func init() {
    sda.SimulationRegister("ExampleHandlers", NewSimulation)
}
```

Define a simulation struct that implements `sda.Simulation`:

```go
type Simulation struct {
    sda.SimulationBFTree
}
```

Define the function that initializes the simulation instance and registers its configuration:

```go
func NewSimulation(config string) (sda.Simulation, error) {
    es := &Simulation{}
    _, err := toml.Decode(config, es)
    if err != nil {
        return nil, err
    }
    return es, nil
}
```

Implement the `Setup` function to initialize the `sda.SimulationConfig` instance and to create a roster and a tree:

```go
func (e *Simulation) Setup(dir string, hosts []string) (*sda.SimulationConfig, error) {
    sc := &sda.SimulationConfig{}
    e.CreateRoster(sc, hosts, 2000)
    err := e.CreateTree(sc)
    if err != nil {
        return nil, err
    }
    return sc, nil
}
```

Finally, implement the `Run` function to create the SDA protocol:

```go
func (e *Simulation) Run(config *sda.SimulationConfig) error {
    ...
    p, err := config.Overlay.CreateProtocolSDA("ExampleHandlers", config.Tree)
    ...
}
```

## Running the simulation

To simulate your protocol, insert the include-path in `github.com/dedis/cothority/protocols.go`, so that the
Cothority-framework knows about it.

Now, in `github.com/dedis/cothority/simul/runfiles`, copy an existing simulation run-file, such as `simul/runfiles/test_channels.toml`. Adjust the Simulation-name and change the parameters to your liking. You can run it like any other simulation now:

 ```bash
cd simul
go build
./simul runfiles/test_yourprotocol.toml
matplotlib/plot.py test_data/test_yourprotocol.csv
```

## Starting the protocol from a service

In a Cothority system the services are responsible for starting and joining
protocols. This section explains how to start and join protocols from a service.
If needed the is a
[tutorial](https://github.com/lbarman/prifi_dev/wiki/Cothority-and-SDA-tutorial)
on how to create a service.

An example of a Cothority node skeleton code for PriFi is available in the
[example-code](https://github.com/lbarman/prifi_dev/tree/example-protocol/sda) branch.
It contains a cammand-line app that can start the PriFi service in either client, trustee
or relay mode in `sda/app/prifi.go`. The service code in `sda/services/service.go` starts
the PriFi protocol when called in relay mode, otherwise it will simply wait to join the
protocol started by the relay node (no action required, SDA takes care of that).
Finally `sda/protocols/protocol.go` contains a very naive protocol instead of the real
PriFi protocol for demo purpose. This protocol sends a message to all it's childrens in the
SDA communication tree and prints the message when it receives it.

The app code defines the commands that are available and the code that is executed for each command.
As an example here is the code for the "relay" command (the others are very similar):

```go
func relay(c *cli.Context) error {
	log.Info("Starting relay")
  // This function reads the config files and sets up a cothority node
	host, err := cothorityd(c)
	log.ErrFatal(err)
  // Get the PriFi service on the nodes
	service := host.GetService(prifi.ServiceName).(*prifi.Service)
	// Get the group of nodes (the participants to PriFi)
	group := getGroup(c)
  // Start the service in relay mode
	log.ErrFatal(service.StartRelay(group))
  // Start the Cothority node (this call will block until the node is shut down)
	host.Start()
	return nil
}
```

The service code is in charge to start or join the PriFi protocol. As an example we show the relay
code as the trustees and clients do not have much to do (they only join the protocol).

```go
func (s *Service) StartRelay(group *config.Group) error {
	log.Info("Service", s, "running in relay mode")

	// Obtain the relay's ServerIdentity from the group file
	// (it is the server with "relay" as a description)
	var relayIdentity *network.ServerIdentity = nil
	nodeList := group.Roster.List
	for i := 0; i < len(nodeList); i++ {
		if group.GetDescription(nodeList[i]) == "relay" {
			relayIdentity = nodeList[i]
			break
		}
	}

	if (relayIdentity == nil) {
		log.Fatal("Group file does not contian a relay")
	}

	// Create the SDA communication tree
	tree := group.Roster.GenerateNaryTreeWithRoot(100, relayIdentity)
  // Instanciate the PriFi protocol
	pi, err := s.CreateProtocolSDA(prifi.ProtocolName, tree)

	if err != nil {
		log.Fatal("Unable to start Prifi protocol:", err)
	}
  // Start the protocol
	pi.Start()

	return nil
}
```

Finally we show the naive example protocol:

```go
const ProtocolName = "Protocool"

// Define message struct
type MyMsg struct {
	Text string
}

// The message handler functions must take a struct containing a
// network registered message struct (here MyMsg) and a *sda.TreeNode
// which will contain the TreeNode that sent the message.
type MyMsgStruct struct {
	*sda.TreeNode
	MyMsg
}

// This contains the protocol's state on one node and must implement
// the sda.ProtocolInstance interface (most of it is implemented by
// the contained TreeNodeInstance, we only have to implement Start())
type MyProtocol struct {
	*sda.TreeNodeInstance
}

/* Register protocol and packet types with SDA on initialization */
func init() {
	network.RegisterPacketType(MyMsg{})

	sda.GlobalProtocolRegister(ProtocolName, newProtocolInstance)
}

// This is called by the service when starting the protocol
func (p *MyProtocol) Start() error {
	log.Info("Starting PriFi protocol...")

	// This naive protocol sends a kind message to all the children nodes
	msg := MyMsg{
		Text: "Hello children !",
	}

	log.Info("Sending message to children...")

	for _, c := range p.Children() {
		log.Info(c.ServerIdentity)
		err := p.SendTo(c, &msg)
		if err != nil {
			log.Info("Error while sending msg:", err)
		}
	}

	log.Info("Messages sent !")

	return nil
}

// This is automatically called by the SDA when a message of type MyMsg is received
// See also MyMsgStruct comments
func (p *MyProtocol) HandleMsg(msg MyMsgStruct) error {
	text := msg.Text
	log.Info("Received message:", text)
	return nil
}

// Creates a new protocol instance (see MyProtocol comments)
func newProtocolInstance(n *sda.TreeNodeInstance) (sda.ProtocolInstance, error) {
	// Initialize protocol state
	pi := &MyProtocol{
		TreeNodeInstance: n,
	}

	// Register message handler(s). These functions are called by the SDA when the
  // node receives a message of the type of the Handler function's parameter.
	if err:= pi.RegisterHandler(pi.HandleMsg); err != nil {
		log.Fatal("Could not register handler:", err)
	}

	return pi, nil
}
```

For explanations on how to run this code, see the
[example-code](https://github.com/lbarman/prifi_dev/tree/example-protocol/sda) readme.
