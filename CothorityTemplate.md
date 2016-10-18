# Cothority Template

A template to help you get started. At

https://github.com/dedis/cothority_template

you find a template that is useful to start your own experimentations before working directly on the master cothority-tree. This page will walk you through the different parts of that template.

## Installation

We suppose that you set up go according to https://golang.org/doc/install and that you are running it on a MacOSX or Linux machine. All this might also work under Windows, but it has not been tested.

### Getting the sources

```
go get gitub.com/dedis/cothority_template
cd $GOPATH/src/github.com/dedis/cothority_template
go get -t ./...
```

### Testing the code

To verify that everything is installed correctly, you can type

```
go test ./...
```

At DEDIS-lab we love testing. We encourage you to http://agiledata.org/essays/tdd.html all your development. So keep those tests going!

## The big picture

In the directory of the template you find the following three parts:

* protocol - in the template, the protocol is a children-counting protocol that returns the total number of children.
* service - runs the protocol if the user calls it through the API
* app - 

## A Protocol

what to take care of if you want to do your own protocol

## A Service

how you can launch other protocols from a service and store data

## An App

create an app that interacts with a service or even starts its own Conode
