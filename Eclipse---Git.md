# Git
To know how git work or what is? Google it! **=)**

Remember this: When you work with a git project there are two "workspaces", the original repository (remote/cloud) and your local copy (your pc).

# Pull
Before you work in the code, you will need update your local workspace with the remote. This action is made it with the Pull option. To make Pull in Eclipse you need do the following:
* Right-click over root project (Example. _1-2b-TP1_)
* Select **Team** option
* Select **Pull** option

# Commit
When you are working on the project you are working local, so when you make change in the code and this change work correctly into the project you need "save" this changes. To save locally you just need **save**, but how you save this changes in the original repository? Well with a **Commit**

In Eclipse you will do: 
* _Right-click_ over the file  that you edit.
* Select **Team** option.
* Select **Commit...** option
* A new window will be displayed

## Commit Changes to Git Repositoy
* In this window you will put a message with the change that you made
* Set the Author: **Name** and **Commiter**
* **Commit**

**Note** : Verify in the File area that the only file(s) selected is/are the file(s) that you edit!. A best practice to work with Git and Commits is: _for every change that you made, you make a new commit._

# Push
Finally you made all changes into the code and this work fine in your local environment. You make N commits to create the new functionality in the code. So this change need be updated in the original repository (remote). To do this follow the next steps:
* Right-click over the root project (Example: _1-2b-TP1_)
* Select **Team** option
* Select **Push Branch _<branch_name>_** option (Example: _Push Branch desa_ )
* A new window will be displayed (_Push Branch <branchName>_ )

## Push to branch in remote
* Verify that the name of the branch correspond with the correct branch.
* Verify that _Merge upstream commits into local branch_ is selected
* **Next**

## Push Confirmation
You can verify the list with all commits that you make in your local environment
**Finish**
When the push process finish a new window will displayed with the information with all commits and the URL.

Press **OK**

**Note:** A best pratice before to do a push is do a pull into the code, thus you can be sure that you have the lastest version of the repository in your local environment

**DONE!**