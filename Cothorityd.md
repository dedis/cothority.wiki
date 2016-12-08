# Cothorityd

Cothorityd is the program that allows you to run a Conode on your server. For the server you need:

- 24/7 availability
- 512MB of RAM and 1GB of disk-space
- a public IP-address and two consecutive, open ports
- go1.6 or go1.7 installed and set up according to https://golang.org/doc/install

## Installation

The installation is done running:

```bash
go get -u github.com/dedis/cothority/app/cothorityd
cothorityd setup
```

The setup asks you for a port and then try to get your public IP-address. If that fails, you will have to enter `address:port` manually. Afterwards it asks you where to store the configuration-file. If this is a linux-server, just go with the default.

## Running the server

To run the server you can use the `screen`-program:

```bash
screen -S cothorityd -d -m cothorityd -d 2
```

To enter the screen, type `screen -r cothorityd`, you can quit it with `<ctrl-a> d`. If everything runs correctly, you can check the configuration with:

```bash
cothorityd check -g ~/.config/cothorityd/group.toml
```

## Using cothorityd

Now you are ready to use cothorityd with any of the other servers. You can refer to [[CoSi]] to learn how you can collectively sign a document.

## Updating

To update, enter the following command:

```bash
go get -u github.com/dedis/cothority/app/cothorityd
```

Then you'll have to enter `screen -r cothorityd`, stop it, and launch it again. A bash-script is on its way ;)