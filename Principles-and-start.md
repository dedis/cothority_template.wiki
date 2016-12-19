# Cothority and Onet tutorial

Onet is a library for simulating and deploying decentralized and distributed
cryptographic protocols. It is used by the cothority-project and other, private projects.

[Onet official repository](https://github.com/dedis/onet)
[Cothority official repository](https://github.com/dedis/cothority)

## Terminology

Onet has many concepts and components which are described below:

- Server members of the Onet are called Nodes. They are started by the
Cothority app from the cothority-repository.
- Services are run by nodes. They can keep a persistant state and
be restarted if the node crashes. The services can initiate or join protocols.
- Protocols are an exchange of messages started by a service and joined by the
others.
- Apps are the end-user programs that communicate with the
services to initiate actions (such as requesting node status for the status app).
