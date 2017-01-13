
CoSi is a protocol that enables a decentralized (potentially large) group of independent servers to efficiently issue aggregate Schnorr signatures. These collective signatures (*co-signatures*) convey the same information as a list of conventional signatures but are much more compact and efficient to verify against the aggregate public key of the server group. In practice, a co-signature is not much bigger than an individual Schnorr signature. For further background and technical details, please refer to the [research paper](http://arxiv.org/pdf/1503.08768.pdf).

## Getting Started

To use the code of this package you need to:

-  Install [Golang](https://golang.org/doc/install)
-  Configure your system's [`$GOPATH`](https://golang.org/doc/code.html#GOPATH) variable

To build and install the CoSi application, execute:

```
go get -u github.com/dedis/cothority/cosi
```

## Functionality Overview

```
cosi help
NAME:
   CoSi App - Collectively sign or verify a file; run a server for collective signing

USAGE:
   cosi [global options] command [command options] [arguments...]

VERSION:
   0.10

COMMANDS:
     sign, s    Requests a collectively signature for a 'file'; signature is written to STDOUT by default
     verify, v  Verifies a collective signature of a 'file'; signature is read from STDIN by default
     check, c   Checks if the servers in the group definition are up and running
     server     Starts a CoSi server
     help, h    Shows a list of commands or help for one command

GLOBAL OPTIONS:
   --debug value, -d value  debug-level: 1 for terse, 5 for maximal (default: 0)
   --help, -h               show help
   --version, -v            print the version
```

## Using the CoSi Client

### Configuration

To tell the CoSi client which existing cothority (public key) it should use for signing requests (signature verification), you need to specify a configuration file. For example, you could use the [DEDIS cothority configuration file](../dedis-cothority.toml) which is included in this repository. To have a shortcut for later on, set:

```
export COTHORITY=$GOPATH/src/github.com/dedis/cothority/dedis-cothority.toml 
```

### Usage

To request a collective (Schnorr) signature `file.sig` on a `file` from the DEDIS cothority, use:

```
cosi sign -g $COTHORITY file >> file.sig
```

Alternatively, do:

```
cosi sign -g $COTHORITY -o file.sig file
```

To verify a collective (Schnorr) signature `file.sig` of the `file`, use:

```
cat file.sig | cosi verify -g $COTHORITY file
```

Alternatively, do:

```
cosi verify -g $COTHORITY -s file.sig file
```

To check the status of a collective signing group, use:

```
cosi check -g $COTHORITY
```

This will first contact each server individually and then check a few random collective signing group constellations. If there are connectivity problems, due to firewalls or bad connections, for example, you will see a "Timeout on signing" or similar error message.



## Using the Cosi Server

### Configuration

To configure your CoSi server you need to *open two consecutive ports* (e.g., 6879 and 6880) on your machine.
One port is used to communicate with other conodes, and the second one is used by client applications interacting with conodes over websockets. Then execute

```
cosi server setup
```

and follow the instructions of the dialog. After a successful setup there should be two configuration files:

- The *public configuration file* of your CoSi server is located at `$HOME/.config/cosi/public.toml`. Adapt the `description` variable to your liking and send the file to other cothority operators to request access to the cothority. 
- The *private configuration file* of your CoSi server is located at `$HOME/.config/cosi/private.toml`.

**Warning:** Never (!!!) share the file `private.toml` with anybody, as it contains the private key of your CoSi server.

**Note:** 

- The [public configuration file](../dedis-cothority.toml) of the DEDIS cothority provides an example of how such a file with multiple conodes usually looks like.
- On macOS the configuration files are located at `$HOME/Library/cosi/{public,private}.toml`.

### Usage

To start your CoSi server with the default (private) configuration file, located at `$HOME/.config/cosi/private.toml`, execute:

```
cosi server
```

To increase the verbosity of your CoSi server, start it with:

```
cosi server -d 3
```

To use a configuration file at a custom location, start your CoSi server via:

```
cosi server -config path/to/private.toml
```


## Creating a Collective Signing Group

If you want to setup your own collective signing group, you can concatenate individual public configuration files into one big `public.toml`. The result should look similar to this:

```
Description = "My Test group"

[[servers]]
  Addresses = ["127.0.0.1:2000"]
  Public = "6T7FwlCuVixvu7XMI9gRPmyCuqxKk/WUaGbwVvhA+kc="
  Description = "Local Server 1"

[[servers]]
  Addresses = ["127.0.0.1:2001"]
  Public = "Aq0mVAeAvBZBxQPC9EbI8w6he2FHlz83D+Pz+zZTmJI="
  Description = "Local Server 2"
```

If you run multiple servers on the same machine for experimentation, they must be assigned to different ports, e.g., 2000 and 2001 as in the example above. Alternatively, you can use some or all of the [DEDIS cothority servers](https://github.com/dedis/cothority/blob/master/dedis-cothority.toml).


## Other Standalone CoSi Clients

* C language, signature verification only: in [temporary fork of libsodium](https://github.com/bford/libsodium).
See the new `crypto_sign_ed25519_verify_cosi` function in the
[crypto_sign/ed25519/ref10](https://github.com/bford/libsodium/blob/master/src/libsodium/crypto_sign/ed25519/ref10/open.c)
module, and the test suites for CoSi signature verification in
[libsodium/test/default/sign.c](https://github.com/bford/libsodium/blob/master/test/default/sign.c).
Run `make check` as usual for libsodium to run all tests including these.
* Go language, verification and signing code: in
[temporary fork of golang.org/x/crypto](https://github.com/bford/golang-x-crypto).
See the new [ed25519/cosi] package, with
[extensive godoc API documentation here](https://godoc.org/github.com/bford/golang-x-crypto/ed25519/cosi).
Run `go test` to run the standard test suite, and `go test -bench=.` to run a
suite of performance benchmarks.
