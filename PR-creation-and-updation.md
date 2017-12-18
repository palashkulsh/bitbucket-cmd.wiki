# How to create a new PR  and/or update new PR

## What are PR
PR or pull request is basically a difference or changes which you have made. 
1. Suppose you want to make changes in master branch.
2. One way is you directly make changes and commit them to master branch. But in this  way no one else is aware of the changes you've made. Hence the concept of pull request.You create a pull request first and get it reviewed by someone else. So that no mistake goes to ahead.
3.  Pull request always has a source branch and destination branch
    *   **Source branch** - branch in which you make your changes to.
    *   **Destination branch** - branch to which your changes would merge into.

Eg. You want to make some changes in master branch of your repository
1. checkout to master branch $> git checkout master
2. create new branch , it is in this branch you will make changes to . $> git checkout -b new_br
3. In above example **master branch is destination branch** and **new_br is source branch**
create a new branch by $> git checkout -b your_branch_name

### Creating Pull request
now create PR by $> **bitbucket pr -c -s new_branch -t destination_branch** [this will create pr from source current branch to destination master i.e. your branch will merge in destination_branch]

_in above example PR can be created by **bitbucket pr -c -s new_br -t master**_

### Shortcut for creating pull request
Most of the time you would be creating pull request from current branch with master as destination branch . For this you just need to do **bitbucket pr -c** . _this would automatically take current branch as source branch and master as destination branch_.

### Updating pull request
Now everytime you commit some changes locally, your pull request would get stale if its not updated with changes from destination branch and source branch. There are two ways to keep your pull request up to date. 

**Manual** 
1. git checkout master
2. git pull --rebase
3. git checkout source_branch
4. git pull --rebase
5. git merge destination_branch
6. git push origin source_branch

**Automatic**
1. bitbucket pr -c
    *     This will do all the steps mentioned above in manual steps in just one line. 
    *     Yes you create and update the PR with single statement itself. Nothing special to remember.

Voila your pull request is updated with all the recent changes you have committed locally.