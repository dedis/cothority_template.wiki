In the [protocol](https://github.com/dedis/cothority_template/tree/master/protocol) directory, you will find the implementation of a toy protocol where nodes work together to count how many instances of the protocol there are. It demonstrates how to send messages and how to handle incoming messages.

## Protocol

To implement a new protocol, you must register the kinds of messages it passes, and also the protocol itself:

```go
func init() {
	network.RegisterMessage(Announce{})
	network.RegisterMessage(Reply{})
	onet.GlobalProtocolRegister(Name, NewProtocol)
}
```

The messages are defined in the file **struct.go**. For each message, you need to define the message itself, and the message as it will arrive to you from the cothority server.

After registering, define a struct that implements the [onet.ProtocolInstance](https://godoc.org/github.com/dedis/onet#ProtocolInstance) interface:

```go
type TemplateProtocol struct {
  *onet.TreeNodeInstance
  ...
}

// Check that *TemplateProtocol implements onet.ProtocolInstance
var _ onet.ProtocolInstance = (*TemplateProtocol)(nil)
```

Next, define the function that generates a new protocol instance. Using the newly created onet.ProtocolInstance, you can call RegisterHandler in order to register handlers for each of the message types. Later, the server will choose the correct handler to call based on which message type arrives.

Any state that is needed by the protocol (for example, the ChildCount channel) should be initialized here.

Finally, define the `Start` function that will initiate the protocol instance:

```go
func (p *ProtocolExampleHandlers) Start() error {...}
```

## Simulation

The structure of the [simulation](https://github.com/dedis/cothority_template/tree/master/simulation) directory is quite similar to that of the protocol directory. You must make a struct that implements the [onet.Simulation](https://godoc.org/github.com/dedis/onet#Simulation) interface.

You will need to implement the `Setup` function to return the `*onet.SimulationConfig` instance and to create a roster and a tree.

Finally, implement the `Run` function to create the protocol:

## Running the simulation

To simulate your protocol, update the package import in simulation/protocol.go and simulation/service.go to point to your work.

(the following is out of date)

Now, in `github.com/dedis/cothority/simul/runfiles`, copy an existing simulation run-file, such as `simul/runfiles/test_channels.toml`. Adjust the Simulation-name and change the parameters to your liking. You can run it like any other simulation now:

 ```bash
cd simul
go build
./simul runfiles/test_yourprotocol.toml
matplotlib/plot.py test_data/test_yourprotocol.csv
```
