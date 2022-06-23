The following instructions should work for any code repository, but we will use `DarkLight-EXP/resolution` as an example.

You can develop code from either a branch in the main repository or a fork (to fork a repository, click `Fork` in the top right hand corner of the main page.) Whether you use a fork or simply a branch, the main principles to follow are:

* Merge any code development into the main repository regularly so that all collaborators can access it
* After merging your changes, continue development **from a new branch based on the master branch of the main repository**. Don't continue development on the branch you were using before, which may be out of sync with master and will lead to conflicts later.

The following instructions cover individual tasks you might need. Let us know if something is missing. `$` indicates the command prompt: the stuff **after** this is the command. This is to distinguish the command from what gets printed out.

## Creating a branch for development from your own fork

In your repository, run `git remote -v` and see if your only remote is your fork or if you have the main repository too. Here's what it looks like if you have only got your fork:

```
$ git remote -v
origin	https://github.com/kpachal/resolution.git (fetch)
origin	https://github.com/kpachal/resolution.git (push)
```

If it looks like this for you, we'll need to add the main repository. I usually call it `upstream`: you can call it whatever you like though.

`git remote add upstream https://github.com/DarkLight-EXP/resolution.git`

Now you can see both:

```
$ git remote -v
origin	https://github.com/kpachal/resolution.git (fetch)
origin	https://github.com/kpachal/resolution.git (push)
upstream	https://github.com/DarkLight-EXP/resolution.git (fetch)
upstream	https://github.com/DarkLight-EXP/resolution.git (push)
```

If you already have a remote pointing to `DarkLight-EXP/resolution`, start from here. Fetch any changes to the main repository:

`git fetch upstream`

Create a new branch matching the master from the main repository, but not "tracking" it: that means you won't automatically push to master.

`git checkout -b my-dev-branch --no-track upstream/master`

Make and commit your changes. To push your commits, the first time you push from this branch you'll need to set it to point to a matching branch in the remote. But we want to push it to our fork, not to upstream, so make sure you use `origin` here:

`git push -u origin my-dev-branch`

If you don't have this extra stuff in the command you'll get the error "fatal: The current branch my-dev-branch has no upstream branch." After future commits you can just `git push` as usual.

## Creating a branch for development in the main repository

Make sure your local version of the code is up to date:

`git fetch`

Create a new branch matching the current state of `origin/master`, but not tracking it:

`git checkout -b my-dev-branch --no-track origin/master`

Make and commit your changes. To push your commits, the first time you push from this branch you'll need to set it to point to a matching branch in the remote:

`git push -u origin my-dev-branch`

If you don't have this extra stuff in the command you'll get the error "fatal: The current branch my-dev-branch has no upstream branch." After future commits you can just `git push` as usual.

## Merging your branch into master of the main repository


## Merging someone else's changes into your branch