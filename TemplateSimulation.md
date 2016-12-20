# Simulation

TODO: rewrite this with regard to the new simulations.

In the `cothority/simul`-directory there is a simulation-setup that allows you to run simulations on different platforms. The available platforms are:

- Localhost - run with up to 100 nodes on your own computer (depending on the power of the PC)
- Mininet - add network delay and bandwidth restriction, running on remote PCs (about 300 nodes per PC)
- Deterlab - for the moment the most powerful platform for running simulations, up to 1'000 nodes per PC, running on 32PCs = 32'000 nodes, with network delay and bandwidth restriction

Tu run a simulation, `cd` into the simul-directory and type:

```
go run simul.go -platform localhost runfiles/test_cosimul.toml
```

The `-platform localhost` is the default platform and can be left out. The file `test_cosimul.toml` has the following content:

```
Simulation = "CoSimul"
Servers = 16
Bf = 2
Rounds = 10
CloseWait = 6000

Depth
4
5
6
7
8
9
10
11
12
```
