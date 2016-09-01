# Cothority-SDA

Secure Distributed API - a framework for research, simulation and deployment of crypto-related protocols.

## Architecture

In SDA you define *Service*s that use *Protocol*s which can send and receive messages. Each *Protocol* is instantiated when needed as a *ProtocolInstance*. As multiple protocols can be run at the same time, there can be more than one *ProtocolInstance* of the same Protocol. The SDA makes sure all messages get routed to the appropriate *ProtocolInstance*.

Outside applications can communicate with the SDA over the service-API which is binary but will soon be written using JSON.

For more details, see

* [[SDATerminology]]
* [[Layers]]
* [[Services]]
* [[Protocols]]
* [[Public conodes]]

# Development

## Git-usage

We use a gopkg.in for releases and a rolling, semi-stable **master** branch. Every feature should be done in a **feature**_**issue_nubmer**-branch. Two links that explain this model:

* http://nvie.com/posts/a-successful-git-branching-model/
* https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow

And a third comparing some of the other possibilities:

* http://blog.endpoint.com/2014/05/git-workflows-that-work.html

Before a branch can be merged into **master**, it has to pass Travis and be revised by one or better two engineers.