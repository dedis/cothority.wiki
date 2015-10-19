# Cothority

A new method of collectively signing messages over a large numbers of participants (>10'000)

## Conode

The Cothority Node is a spin-off from the basic cothority-project to provide a standalone, easy-to-install version of a useful timestamper-service. Given a collection of conodes, you can send a hash from a file to be timestamped and wait for the conodes to sign on that hash. With that signature you can prove that your document has been created at a certain time.

For more information on usage, see https://github.com/DeDiS/cothority/tree/conode/app/conode

### Conode and Certificate Transparency

A further project for conode is to write a plug-in to the CT-code at https://github.com/google/certificate-transparency to contact a conode-server for a signature of the SCT. See also https://tools.ietf.org/html/rfc6962#section-3.2

## Development

We use a **master**-branch for releases and a rolling **development** branch. Every feature should be done in a **feature**-branch. Two links that explain this model:

* http://nvie.com/posts/a-successful-git-branching-model/
* https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow

And a third comparing some of the other possibilities:

* http://blog.endpoint.com/2014/05/git-workflows-that-work.html

The problem with git is that it allows only for one main branch, which is the **master**-branch, so some things like committing and closing automatically issues doesn't work :(