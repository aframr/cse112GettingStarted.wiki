# Useful GitHub Things
## Overall workflow
The **master** branch will be our "production" branch, so this branch is protected, i.e. pull requests must pass all tests and be approved by at least one reviewer before merging.
Our **develop** branch will be our main working branch, with individual feature branches branching off of **develop**. Whenever we create a new feature, a new feature branch will be created off of **develop**, and after its completion, merged back into develop.

## Git branching and commands
### Useful commands
`git branch` displays all your local branches.  
`git branch -r` displays all the remote branches. Usually you would use this after doing `git fetch origin`.  
`git stash` will stash away all your changes (essentially discarding all of your changes, but nondestructive: it is still recoverable)  
`git checkout anotherBranch` will switch you to `anotherBranch`.    
`git commit --amend` use this to amend your previous commit if you forgot to add/stage certain files or want to modify your commit message (so first `git add` your forgotten files, then do `git commit --amend`.  

### Creating a new feature (branch)
First make sure you have all your changes committed or stashed.  
`git fetch`  
`git branch -b myFeature develop` creates a new branch `myFeature` based on `develop`  
`git push -u origin myFeature`  pushes the local branch to GitHub

### Committing/pushing your work
While on your feature branch:  
`git add filesToCommit`  
`git commit -m "try to be descriptive"`  
`git pull origin myFeature`  
After fixing merge conflicts and re-staging and committing the changes like above then finally:  
`git push origin myFeature` note there is no `-u` because the branch already exists on GitHub  

### Pulling from a remote branch 
This is when you are working with someone else on a feature.  
`git fetch`  
`git checkout -b remoteBranch origin/remoteBranch`  
Alternatively:
`git fetch origin`  
`git checkout remoteBranch`  

### Merging finished feature branch into develop
First update your feature branch with changes from develop since you started
`git checkout myFeature`
`git fetch`
`git merge origin/develop`

`git checkout develop`  
`git merge myFeature`  
and after all merge conflicts fixed, `git push origin develop`

### Deleting a finished feature branch
`git branch -d finishedFeature`



