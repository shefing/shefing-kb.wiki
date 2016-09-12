  # What is GIT?

  [Git](https://git-scm.com/book/en/v2/Git-Basics-Getting-a-Git-Repository) is a version control system, likely the most popular one these days, used by many open source projects. The most interesting aspect of Git is its 
  Git is great for for many reasons, here are the main ones:

  Make sure you have the [Oh-myzshell git plugin](https://github.com/robbyrussell/oh-my-zsh) installed and that you have of course git installed as well.

  # Why GIT?
  ### Git is safe
  In Git, clients don’t just check out the latest snapshot of the files but they fully mirror the repository. Thus if any server dies, and these systems were collaborating via it, any of the client repositories can be copied back up to the server to restore it. Every clone is really a full backup of all the data. Also, within the  `.git/object/pack` Git is saving all the data, so just do not delete the  `.git directory`  when you do not see your data.

  ### Git is great for parallel programming
  Git branches are very efficient and enable us to develop within branches with no difficulties and no overhead. Easy to create a branch, easy to merge it. 

  ### Git is excellent for collaboration 
  With [Github](www.github.com) and other Git repositories on the cloud, it is easy to involve many stakeholders from everywhere. 

  ### Git is used by most famous open source project
  You will find in [Github](www.github.com) most of the big open source projects. [React-native](https://github.com/facebook/react-native), [AngularJS](https://github.com/angular/angular), [redux](https://github.com/reactjs/redux)...

  ## Using Git

  ### `git --help` and git command --help is the right start

  ### Creating or cloning a repository
  You first need to decide if you want to clone an existing project Git repository (e.g from github) or you're starting a new project and create a new local repository that will be then pushed to github (or some other cloud Git repository).

  #### Create an empty Git repository: `git init`

  The `git init` command creates a new git repository that is implemented via the hidden subdirectory `.git` that is the database of the git repository


  #### Cloning an existing Git repository: `git clone`

  For example, if you want to clone the Git web-countries:

  `git clone https://github.com/sarahmarciano/web-countries.git`

  If you want to clone the repository into a directory named “my-web-countries”:

  `git clone https://github.com/sarahmarciano/web-countries.git my-web-countries`

  ### Status of your local repository
  This is the most common operation, to understand what to do next: 'git add' or 'git commit' or eventually 'git checkout -- <filename>'

  #### Git staging using `git add`

  With Git files may have different status (check it using `git status`)

  * Untracked files: files that were never committed to this repository 
  * Unstaged files: files that are tracked (committed in the past), but were change and not yet added to the stage, so won't be part of the next commit. 
  * Staged files: files that are tracked and were added via `git add` into the repository. They will be in the next commit (unless you `stash` them). 
  * Committed files that are not modified, may be you need to push them to the upstream remote(s). 

  The `git add` idea is nice since it enable you to commit part of your change. The regular flow will be to do `git status` and then `git add` selectively. 

  * **git status**- Show the working tree status.

  Interesting flags: `git add --all` (-a), `git add --dry-run` (-n), `git add --interactive` (-i)

  * **git add**- Transform a file to be staged.

  The git add command save the changes of the modified files but still don't add it to the local repository. 

  `syntax: git add [file-name]`

  For example:

      cat > README.md
      git add README

  if you want to update all the modified files you can write `git add *`

  For example:

      cat > REmaster`
      cat > new-file.md
      git add *

  and it's transforms the both files to be staged.

  * **git commit**- Record changes to the repository.
  For doing the git commit command your files must be staged, otherwise all the unstaged file won’t go into this commit.

  `syntax: git commit [optional: -m]`

  `git commit` 

  In this case the default commit message contains the latest output of the git status command.
  If you want to enter your own message use the -m flag, for example:

  `git commit -m "Thts is my first commit"`

  Here the message will be: "This is mt first commit"

  * **git push**- Push commits made on your local branch to a remote repository.

  The git push command push your local changes to your online repository.

  `syntax: git push [REMOTENAME] [BRANCHNAME]`

  For example:

  `git push origin master`

  * **git branch**- List all the branches.

  List all the branches of your local repository and and show you the branch that you are on.

  `syntax: git branch`

  For example:

      git branch
        master
      * second

  * **git checkout**- Switch branches or create new branches.

  The git checkout command switch branches, if you add the b flag the command will create a new branch and switch to the new branch.

  `syntax: git checkout [optional: -b] [branch-name]`

  For example:

      git branch
        master
      * second
      git checkout master
      Switched to branch 'master'
      Your branch is up-to-date with 'origin/master'.

  Or to create a new branch:

      git checkout -b third
      Switched to a new branch 'third'
      git branch           
        master
        second
      * third

  * **git merge**-  Join two or more development histories together

  The git merge command join a branch to the master branch.

  Before you are running the git merge command you have to check out the branch you wish to merge into.

  `syntax: git merge [branch-name]`

  For example:

      git:(master) ls
         css  gulpfile.js  index.html  new  node_modules  package.json  README.md  styles.scss

      git:(master) git merge second
         Merge made by the 'recursive' strategy.
         f | 1 +
         1 file changed, 1 insertion(+)
         create mode 100644 f
      git:(master) ls
      css  f	gulpfile.js  index.html  new  node_modules  package.json  README.md  styles.scss

  You can see there the file f that was added to the master branch.

  * **git pull --rebase** - Merging upstream changes into your local repository is a common task in Git-based collaboration workflows.

  `syntax: git pull` 

  --rebase  - Reapply commits on top of another base tip.

