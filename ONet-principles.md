# Cothority and Onet tutorial

Onet is a library for simulating and deploying decentralized and distributed
cryptographic protocols. It is used by the cothority-project and other, private projects.

* [Onet official repository](https://github.com/dedis/onet)
* [Cothority official repository](https://github.com/dedis/cothority)

## Terminology

Onet has many concepts and components which are described below:

- Server members of the Onet are called Nodes. They are started by the
Cothority app from the cothority-repository.
- Services are run by nodes. They can keep a persistant state and
be restarted if the node crashes. The services can initiate or join protocols.
	* Can start protocols
	* Communicate with other service-instances
	* Communicate with the clients through an API
	* Have state that is kept over reboot of the cothorityd binary
- Protocols are an exchange of messages started by a service and joined by the
others.
	* Have a well-defined number of steps
	* Have an entry and an exit point
	* Are usable for different purposes
- Apps are the end-user programs that communicate with the
services to initiate actions (such as requesting node status for the status app).
- Cothority is a collective authority formed by any group of two or more conodes.
- Conode - or a Cothority-node: `cothority` running on a server.
- Roster - the list of conodes present in a cothority

## The big picture

In the directory of the template you find the following parts:

* top directory - a library that implements a client to talk to the service
* **app** - a command-line tool to interact with service running inside the conodes
* **protocol** - an example protocol, which is a children-counting protocol that returns the total number of children.
* **service** - runs the protocol if the user calls it through the API

You can test your code at 3 different levels, from smallest to biggest:

* **go-test** - using `LocalTest`, protocols and services can be tested using to golang-framework
* **integration testing** - a small bash-testing framework is available to write full integration tests for the applications to make sure that everything will work for the users
* **[[simulation|TemplateSimulation]]** - when running tests with a bigger number of nodes (more than one hundred), a simulation can launch the required nodes on a simulation platform like Deterlab, servers with Mininet or any cloud-platform with an SSH-access

The Go tests should be written for protocols, services and apps alike, while the simulation is only necessary if you want to measure the performance of your protocol. Integration testing is only used for apps.

