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

# Creating a new repository

To create a new repository using the ONet library, you can clone 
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

