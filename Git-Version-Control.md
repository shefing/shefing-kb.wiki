# What is GIT?

[Git](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository) is a version control system, likely the most popular one these days, used by many open source projects. The most interesting aspect of Git is its distributed nature, Git will bring the full repository on each local development machine, in addition to the "central" repository (for us in [Github](www.github.com)).

To install git read our [[Setting up Linux#initial-setups]] for more information, or for more detailed information read the [Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) chapter. Make sure also you have the [Oh-myzshell git plugin](https://github.com/robbyrussell/oh-my-zsh) installed, it is usefull since its add to the shell prompt the current branch and the current status.

# Why GIT?
## Git is safe
In Git, clients don’t just check out the latest snapshot of the files but they fully mirror the repository. Thus if any server dies, and these systems were collaborating via it, any of the client repositories can be copied back up to the server to restore it. Every clone is really a full backup of all the data. Also, within the  `.git/object/pack` Git is saving all the data, so just do not delete the  `.git directory`  when you do not see your data.

## Git is great for parallel programming
Git branches are very efficient and enable us to develop within branches with no difficulties and no overhead. Easy to create a branch, easy to merge it. 

## Git is excellent for collaboration 
With [Github](www.github.com) and other Git repositories on the cloud, it is easy to involve many stakeholders from everywhere. 

## Git is used by most famous open source project
You will find in [Github](www.github.com) most of the big open source projects. [React-native](https://github.com/facebook/react-native), [AngularJS](https://github.com/angular/angular), [redux](https://github.com/reactjs/redux)...

# Using Git

## Help

`git --help` and `git command --help` is the right start

## Creating or cloning a repository
You first need to decide if you want to clone an existing project Git repository (e.g from github) or you're starting a new project and create a new local repository that will be then pushed to github (or some other cloud Git repository).

### Create an empty Git repository: `git init`

The `git init` command creates a new git repository that is implemented via the hidden subdirectory `.git` that is the database of the git repository


### Cloning an existing Git repository: `git clone`

For example, if you want to clone the Git web-countries:

`git clone https://github.com/sarahmarciano/web-countries.git`

If you want to clone the repository into a directory named “my-web-countries”:

`git clone https://github.com/sarahmarciano/web-countries.git my-web-countries`

## Status of your local repository
This is the most common operation, to understand what to do next: `git add` or `git commit` or eventually `git checkout -- <filename>`

## Git staging 
Use `git add`

With Git files may have different status (check it using `git status`)

* Untracked files: files that were never committed to this repository. 
* Unstaged files: files that are tracked (committed in the past), but were change and not yet added to the stage, so won't be part of the next commit and they are currently only changed in your working directory. 
* Staged files: files that are tracked and were added via `git add` into the repository. They will be in the next commit (unless you `stash` them). Git maintain an "Index" for the staged files. 
* Committed files that are not modified, may be you need to push them to the upstream remote(s). Git maintain the commited files in its database inside the pack files and the last commit in the current branch is pointed by 'HEAD'

The `git add` idea is nice since it enable you to commit part of your change. The regular flow will be to do `git status` and then `git add` selectively. 

![git workflow](https://git-scm.com/book/en/v2/book/07-git-tools/images/reset-workflow.png)


## Record changes to the repository
Use `git commit` to commit all staged files. Unstaged (and untracked) files won't be commited. You can use (not recommended) `git commit -a` if you really hate this staging idea.
Interesting flags -m to add a comment (mandatory), squash to compress multiple commmits in one, -n to dry run...

## Commit history

Use `git log` that have plenty of smart flags to filter and display the history in a smart way. Read [Viewing commit history](https://git-scm.com/book/en/v2/Git-Basics-Viewing-the-Commit-History) for details.

## Undo stuff

* **Unstage** a file but still keep it as is (modified) in your current directory using `git add` using `git reset HEAD <filename>` that is reseting the HEAD to HEAD (nop) and reseting the Index (that implement the Git stage) to HEAD and that exactly what we want. The working directory is not modified so if we made a change, we still have an opportunity to commit it by doing later on `git add` and `git commit`. Without a path, just `git reset HEAD` will simply unstage all what has been staged. More about reset command in this excellent explanation [Reset demystified](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified). 

* **Undo working directory modifications and unstage** to return to the last commit status in both stage and index will be done using the hard flag: 'git reset --hard HEAD' (with a path for partial undo).

* **Undo working directory** `git checkout -- filename`, be careful it is not undoable

* Modifying the last commit is also easy and can be done using `git commit -amend`. For example if you had forgot to stage some files you can `git add` them and then `git commit --amend` to recommit the change. Note that if you did not modified the index (=stage) and run `git commit --amend` it will just enable you to re-edit your commmit comment, very useful for fixing typos...

* Undo a faulty commit is also possible. Once you've identified, using `git log`, you can do `git revert <commit>` to create a new commit in the repository that will revert to the version in <commit>, that means it will apply in a new commit the inverse patch than the commit you're reverting. This has no impact on the stage neither on the working tree. To also have your working tree impacted, invoke `git checkout` or `git reset --hard HEAD` after the revert. 

* Alternate way to revert that is MORE agressive is to reset the HEAD to a older commit using `git reset HEAD~4` for example to reset the HEAD 4 commits back. Notation is tricky
** HEAD == HEAD~0 is the current commit so basically `git reset --soft HEAD` doesn't do anything (with other mode like --mixed or --hard it does impact the stage and the working directory respectively). 
  * HEAD~ == HEAD~1 is one commit older
  * HEAD~n is n commit older
  * See more about this in the [Revision Selection](https://git-scm.com/book/en/v2/Git-Tools-Revision-Selection) chapter.
* You can also use a commit ID and reset directly to it. 
Note that running `git reset <commit>` on older commit will create issues for other local repo that will pull from the central repo and will require to use --force. 

* `git checkout -- <filename>` is another option to checkout to the working directory all files from the current branch and current HEAD. With no path it will apply to the whole working directory. Use carefully since you will lost definitely your working directory content.

## Remote repository and branches

* To create a branch and immediately switch to it: `git checkout -b <branchname>` that is equivalent to 
```
git branch <branchname>
git checkout <branchname>
```

* To switch back and forth among existing branches in your repository
```
git checkout <brancha>
git chechout <branchb>
```

* To push the branch to origin (github for us), you need to tell git what is the remote and the branch in the remote to push to:
`git push origin <branchname>`

Once you've pushed the first time this way, the `.git/config` file will store this information and further pushes can be done implicitly with just a`git push`.

* Once you want to merge your branch to another (integration) branch, let's say `master` you just just switch to the integration branch and run merge:
```
git checkout master
git merge <branchname>
```


* When working on a branch created by another developer you can just do  `git checkout <branchname>`  so you will have 'branchname' both local and in the remote

* When cloning a repository, git will be default call the original repo 'origin'.

* Use `git remote` to list all remote. `git remote add` to add a remote. This is necessary when a git repository started locally. Simple configuration is to have one central remote (github) and multiple local development repositories on the developers laptop.

* Branch in your local repository will  "track" the "equivalent" branch in the remote repository serving as central repository. The remote branch is called the "upstream" branch and the local is the "tracker" branch.


`git branch --track <remote/branch>` if you want the local branch to track the remote branch

** Only when the current local branch had configured upstream, the push and pull will work with no parameters. 

* Use `git pull` and `git push` to update the upstream remote. Note that `git push` is a shortcut for `git fetch` and `git merge`.

** Note that all the tracking is recorded in a very important file called `.git/config` that can be shared among developer to ensure we have the same mapping.

* List all the branches using `git branch`
It will add a '*' to mention the current branch

* Switch branches or create new branches with `git checkout`

With the '-b' flag the command will create a new branch and switch to it.

* To merge a branch your hotfix branch 'hf434' into master you have first to switch to the master branch using `git checkout master` and then to merge the 'hf434' using `git merge hf434`. Then you will delete the branch by using `git branch -d hf434`.

* To detect branches that were merged and not deleted you do `git branch --merge` and all merged branch but the current could be deleted.

* To detect branches that were not merged and so may contain valuable work not integrated, use `git branch --no-merged`

* Learn more about remotes in [Working with remote](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) chapter
* Learn more about branches in the [Git branches](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell).


### Merge strategy

There are several and different way to conclude successful work done in a branch, and there are nicely detailed in this [Atlassian article: Pull Request Merge Strategies: The Great Debate](https://developer.atlassian.com/blog/2014/12/pull-request-merge-strategies-the-great-debate/). To make it short
- Merge, with or without fast forward when the merge is trivial. Merge basically create a new commit that have two parents commit. 
- Rebase, with out without squashing (that can also be done in merge). Rebase basically re-write the history of the rebased branch and apply one by one the commits of this branch.

When to use merge and when rebase ? If you hesitate, go on the safe side and use merge. If you are the only one working on that branch, if you're not concerned by changing the commit UUIDs, and if you do not have plenty of commits in your branch, it may makes sense to rebase. If your branch is already in origin and or contains many commits, go on merge. 

## Gitflow workflow to manage development and production 
![gitflow workflow by Vincent Driessen](http://nvie.com/img/git-model@2x.png)
* Not just one integration branch but two: `develop` for integrating all development work, and `master` to integrate all work done in production
* All development branches are fork from `develop` and merged back to `develop`
* Once willing to push a new release, we merge `develop` to `master`. If there is a stabilization effort that we do not want to mix with next release development, we can create a `release` branch that will have to be ***double merged*** both to `develop` and `master`
* All fixes in master shall be double merged when relevant to develop as well
* if difficult bugs appear in production, bug fixes branch can be created and will also have to be double merged.
* [Vincent Driessen post](http://nvie.com/posts/a-successful-git-branching-model/)
* [Atlassian tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows#gitflow-workflow)


## Remote authentication

When accessing the git central repository on the server (github), we need to be authenticated. There are two way to mention remotes, using git URL or using https URL. When cloning from hithub, pay attention it offers the two different URLs git and https. 
The advantage of git URLs (git@github.com:philjoseph/shefing-kb.wiki.git) is that it uses the key you can store in your user setting in github. Otherwise you will have to enter your password


`git config --global user.name "Philippe Cohen"
git config --global user.email philc@shefing.com

## Useful Studio code plugin
[Git History, Search and More (including git log)](https://github.com/DonJayamanne/gitHistoryVSCode)

## Resources
* [Reference manual](https://git-scm.com/docs) that is exactly like the --help output and that should be used to review the detail of a command 
* [Pro Git book](https://git-scm.com/book/en/v2) that is an excellent book and should be the first resource to learn git. 