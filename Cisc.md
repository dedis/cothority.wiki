# Cisc Identity SkipChain

Using Cisc you can get your own, provisioned (you chose who holds your data) 
blockchain to store your data. We have a first implementation of Cisc that 
can store SSH-public keys that can be updated for key rotations or whenever 
you're adding a new device or a new server.

But you can also use Cisc to store any data, as it has a key/value storage 
backend, where you can enter any data you want. While the data is stored on a 
Cothority, you have a set of devices that decide what data is appended to your 
blockchain, by voting on new versions of that data.

For using up Cisc, you need to:

1. Create your own, personal blockchain, using the DEDIS-Cothority or your own
2. Add devices who are allowed to evolve the blockchain
3. Add ssh-keys to the blockchain
4. Follow the blockchain with a server

Once setup, whenever you want to add a ssh-key or want to rotate all your keys, 
you can do so with 2 or 3 devices that will add a new block to your blockchain,
which the server can fetch and install the new ssh-keys.

## Create your blockchain

## Add devices

## Add SSH-keys

## Follow the blockchain