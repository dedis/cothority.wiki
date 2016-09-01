Here is a list of the layers of the SDA, starting with the top-most layer:

* Node / ProtocolInstance - each ProtocolInstance is separate and can communicate with the other ProtocolInstances of the same run
* Host / Overlay - the networking-part of the SDA where messages are handled and routed to the correct Node
* Cothority - the binary running all protocols. When started it will wait for a message to start a ProtocolInstance
* Server - can have one or more cothorities at the same time with different configurations.

