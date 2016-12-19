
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
