# Git best practices

The aim of this page is to serve as an extension and reminder of the git seminar taught by [labra](https://github.com/labra).

I know that it may be a lot of new stuff for the majority of you, but follow these guidelines will help us in order to keep the project clean, avoid possible conflicts, learn useful things for the future and the most important part: to have working code.

## Configuration settings

> **Note:** This configuration should be done before creating a new branch

As [labra](https://github.com/labra) mentioned, one of the most important things is to indicate your personal information, so that all the your commits will be labeled correctly. To do that, we must configure our name and email:

```
$ git config --global user.name "Your Name"
$ git config --global user.email "example@example.org"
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

In our case, at this moment, we only have one remote repository (this repository in GitHub). You can have as many remotes as you want, and by default, the main/first repository is called `origin`.
In order to update our local snapshot of all remote repositories we use this command:

```
$ git fetch
```
If we want just one repository, for instance `origin`:
```
$ git fetch origin
```
For this time, we can use only `$ git fetch`.

Once we fetch the remote repository is time to get its `master` branch (or whatever other branch we want) in our local repository. To do that there is two main approaches:

* Replace the local branch with the remote one (**recommended**):
```
$ git rebase origin/master
``` 
* Or merge the remote changes into the local branch:
```
$ git merge origin/master
```

As [labra](https://github.com/labra) said, there is a short hand for `fetch` and `merge` that is:
```
$ git pull
```

There is a flag for use `pull` with `rebase` instead of `merge`:
```
$ git pull --rebase
```
Here takes part the last configuration parameter we haven't explain: `$ git config --global branch.autosetuprebase always`. This configure all the new branches to use `rebase` instead of `merge`.


As we configure above merges as no fast-forward, each merge creates a new commit. We don't want a new commit every time we update our local branch, this will mess up our history. Thereby, is more advisable use `fetch` and `rebase`. 

## Commits

A commit is a *copy* of our current work. 

The less the changes in a commit, the better. This will help us **a lot** when reading the differences and identifying what's wrong in our project, and also understand easily the history.

#### What files have been changed
```
$ git status
```

#### Adding changes
Before creating a new commit we have to add all the changed files from the last commit. There are some variants:

* Add a specific file:
```
$ git add myfile.txt
```
* Add the current directory:
```
$ git add .
```
* Add everything:
```
$ git --all
```
`$ git -A` is a shorthand for the latest.

The differences between `$ git -A` and `$ git add .` is that the first is doing `$ git add .` and then `$ git add -u`. `$ git add -u` looks also in tracked files, so that if one file is removed it will notice that. For avoid headaches now, as [labra](https://github.com/labra), I recommend to use `$ git -A`.

#### Save the changes

Once we have all the desired files added, the last thing is to create a commit. As always, we can do it in several ways:

* Create a commit with title
```
$ git commit -m "My message here"
```
* Create a commit with title and description (It is recommend to put a description when something weird has been done in the commit)
```
$ git commit -m "My message here" -m "My description"
```
* Create a commit and open a editor for write the message and description
```
$ git commit
```

I prefer the last one, it opens the editor indicated in `$ git config --global core.editor`, and if we abort the writing without save the commit is not made. If you choose this approach, the first line will be used for the title and for put a description you must leave a blank line after the title and write in the third line whatever you want. You may have something like this:
```
My title here 

My description here 

# Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit.
```

Once you have done the commit, it is time to move all the changes to the remote repository, we don't want to lose anything. The instruction for this is `push` and assuming we are sending the changes to our repository in GitHub:
```
$ git push origin the-branch-we-want-to-push
```

## Workflow example

Imagine we have to add a feature for listing all the users in our project, the workflow may be the following:
We start from the `master` branch. The first thing is to update the remote changes:
```
$ git fetch
$ git rebase origin/master
```
Then we create a branch where we are going to develop the feature:
```
$ git checkout -b feature/listing-users
```
After make all the changes and develop everything, we save our work:
```
$ git status
$ git add -A
$ git commit
$ git push origin feature/listing-users
```
It is time to test everything works with our partner's code:
```
$ git checkout dev
$ git fetch
$ git rebase origin/dev
$ git merge feature/listing-users

```
Once we are sure that all works perfectly, only last to put this in production:
```
$ git push origin dev
$ git checkout master
$ git fetch
$ git rebase origin/master
$ git merge feature/listing-users
$ git push origin master
```



## More information
* [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/)
* [Git official page](https://git-scm.com/)
* [Pro Git book](https://git-scm.com/book/)
