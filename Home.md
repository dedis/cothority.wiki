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

[[Development]]