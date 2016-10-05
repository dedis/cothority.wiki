## Git-usage

We use a gopkg.in for releases and a rolling, semi-stable **master** branch. Every feature should be done in a **feature**_**issue_nubmer**-branch. Two links that explain this model:

* http://nvie.com/posts/a-successful-git-branching-model/
* https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow

And a third comparing some of the other possibilities:

* http://blog.endpoint.com/2014/05/git-workflows-that-work.html

Before a branch can be merged into **master**, it has to pass Travis and be revised by one or better two engineers.