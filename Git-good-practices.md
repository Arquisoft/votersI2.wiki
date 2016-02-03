# Git good practices

The aim of this page is to serve as an extension and reminder of the git seminar taught by [labra](https://github.com/labra).

I know that it may be a lot of new stuff for the majority of you, but follow these guidelines will help us in order to keep the project clean, avoid possible conflicts, learn useful things for the future and the most important part: to have working code.

## Configuration settings

> **Note:** This configuration should be done before creating a new branch

As [labra](https://github.com/labra) mentioned, one of the most important things is to indicate your personal information, so that all the your commits will be labeled correctly. To do that, we must configure our name and email:

```
$ git config --global user.name ‘Your Name’
$ git config --global user.email ‘example@example.org’
```

Later, I will cover the workflow in git with branches, but at this moment let's trust me and configure this two things:
```
$ git config --global merge.ff false
$ git config --global branch.autosetuprebase always
```

By default, git uses `vi` editor, what means that if you do `$ git commit` without message, this editor will be open. To change that, for example for nano:
```
$ git config --global core.editor nano
```

## Branches

In order to maintain a clear project, I encourage you to use branches for each feature or fix you will make. 
All the branches **should be created from `master`**, otherwise we have a lot of chances of mess up the project.

### Branches classification
First of all, we have the `master` branch. This branch is supposed to be the *production* branch, what means that all the code in this branch **must be working code**. Then, the fact that we create all the branches from here help us to be sure that the code, at the beginning, works.  

There will be another branch called `dev`, where all the new branches will be merged in order to test that all the code is working, and after merge the feature branch into `master`.
> **Never** merge `dev` into `master`.

For every feature we will create a branch from `master` called `feature/a-meaningful-name`, where `a-meaningful-name` will be a short name that help us to identify what is the aim of this branch. If the branch is a fix instead of a feature the name could be `fix/a-meaningful-name`.

### Branch workflow

To create a branch we use the following command **from `master`** (don't forget create branches only from `master`, at least for this project):
```
$ git checkout -b name-of-the-branch
```
That is a shorthand for this:
```
$ git branch name-of-the-branch
$ git checkout name-of-the-branch
```
The first command, `$ git branch`, creates a new branch and `$ git checkout` move from the current branch to the given branch.

When we want to merge a branch into another, we have to move to the branch where we want to merge the changes into and then merge the desired branch. For instance, suppose that we want to merge our changes into `dev` to see if everything works:
```
$ git checkout dev
$ git merge feature/something-cool
```

Here is when the configuration `$ git config --global merge.ff false` has sense. Set this configuration is the same that doing `$ git merge --no-ff` each time. What this flag do is to avoid a fast-forward merge, what means that in every merge a commit will be created for indicate this merge. This creates a more readable history and will help us to understand each change.


## Work with a remote repository

In our case, at this moment, we only have one remote repository (this repository in GitHub). You can have as many remotes as you want, and by default, the main/first branch is called `origin`.
In order to update our local snapshot of the remote repository we use this command:

```
$ git fetch
```

---

For instance, if we want to add a feature for listing all the users in our project, the workflow may be the following:


## More information
* [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)

