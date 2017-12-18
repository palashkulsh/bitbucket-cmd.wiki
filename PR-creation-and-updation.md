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

now create PR by $> bitbucket pr -c [this will create pr from source current branch to destination master i.e. your branch will merge in master]