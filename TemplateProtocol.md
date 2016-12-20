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
