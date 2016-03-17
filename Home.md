# Cothority-SDA

Secure Distributed API - a framework for research, simulation and deployment of crypto-related protocols.

## Architecture

In SDA you define *Protocol*s that can send and receive messages. Each *Protocol* is instantiated when needed as a *ProtocolInstance*. As multiple protocols can be run at the same time, there can be more than one *ProtocolInstance* of the same Protocol. The SDA makes sure all messages get routed to the appropriate ProtocolInstance.

Here is a list of the layers of the SDA, starting with the top-most layer:

* Node / ProtocolInstance - each ProtocolInstance is separate and can communicate with the other ProtocolInstances of the same run
* Host / Overlay - the networking-part of the SDA where messages are handled and routed to the correct Node
* Cothority - the binary running all protocols. When started it will wait for a message to start a ProtocolInstance
* Server - can have one or more cothorities at the same time with different configurations

# Development

## Discussion

Here is a list of issues that need discussion. If you have an account, just chime in:

* Refactoring
  * [[RefPublicPrivate]] - what methods of Overlay and Node need to be public and which need to be private?
  * [[RefOverlayNode]] - can we somewhat merge part of our structure?
  * [[RefResearch]] - do we need to outsource some protocols to have a 'stable' and a 'development' SDA?
* Enhancing
  * [[EnEncrypt]] - we need to encrypt the traffic - how?
  * [[EnGossiping]] - how to communicate between nodes when nothing happens
  * [[EnTree]] - add methods to get easily from a TreeNode to an Entity and back
  * [[EnConnections]] - protocols might need UDP connections or IPv6 connections
* API
  * [[APIHighLevel]] - where starts 'high level' and what should be constant for the next few versions
  * [[APILowLevel]] - where starts 'low level' and what should be constant for the next few versions

## Prototyping

For new ideas, use prototypes.

## Git-usage

We use a **master**-branch for releases and a rolling **development** branch. Every feature should be done in a **feature**-branch. Two links that explain this model:

* http://nvie.com/posts/a-successful-git-branching-model/
* https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow

And a third comparing some of the other possibilities:

* http://blog.endpoint.com/2014/05/git-workflows-that-work.html

The problem with git is that it allows only for one main branch, which is the **master**-branch, so some things like committing and closing automatically issues doesn't work :(