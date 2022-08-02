$ git checkout master  
$ git pull  
$ git checkout \<workingbranchname>  
$ git merge master  
$ git push  

# update working branch from repository and keeping local changes

git stash  
git pull  
git stash pop  

# get a new branch from repository

git fetch --all  
git checkout -b \<branchname>  
git branch --set-upstream-to=origin/\<branchname> \<branchname>  
git pull  

# to ammend a pull request with latest commit (used in pull request updates)

git commit --amend -am "new message"  

# to exclude a file from a commit

git commit --assume-unchanged <path/file>  
or  
git update-index --assume-unchanged "\<path to file from root>"  

# create new branch from another existing branch
.
 	-- if not already cloned  
git clone <repository to clone>  
	-- change into directory  
git fetch --all  
	-- do not use -b below if branch already esists  
git checkout -b \<branch name you wish to branch from>  
	-- next command only to ensure local branch is up to date with remote branch data  
git pull   
git checkout -b \<new branch name> \<branch name you wish to branch from>  
git push --set-upstream origin \<new branch name>  
	-- new branch should now exist locally and on remote server (github)  

# Create new branch from current local branch keeping current changes that has not been commited yet

git checkout -b \<newbranchname>  
git push --set-upstream origin \<newbranchname>  
git commit -am "<message>"  
git push  

# to not add all changed files to checkin you may want to just add specific files to a changed commit

git add "\<path to file from root>"  

# to rebase from a specific branch

git reset --hard \<commit id>  

# commit and push only the files that had changes

git commit -am "\<message>"  
git push  