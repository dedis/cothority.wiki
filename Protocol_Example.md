# Example protocols

Two protocols that show how to implement a protocol using either handlers
or channels. The CoNet allows for both implementations, and depending on the
protocol, one or the other makes more sense:

- channels - if your protocol needs a clear order of the messages, channels
make it possible to treat messages in the correct order
- handlers - if the messages can arrive in any order and should treated 
out-of-order, handlers offer this possibility