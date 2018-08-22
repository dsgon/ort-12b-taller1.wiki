**Note**: You need first get Java JDK installed and Eclipse. You also need to obtain a valid github account 

* Open Eclipse and set your workspace. This path must be the same where you will clone the repository

# Git Repositories window
* Go to **Window** > **Show View** > **Other...**
* Select **Git Repositories** from _Git folder_ and press **OK**
* A new window is displayed at bottom-left of Eclipse window with the label _Git Repositories_

# Clone Repository
* Select **_Clone a Git repository_** option and a new windows will be displayed
* Paste the following URL into **URI** field: `https://github.com/dsgon/ort-12b-taller1.git`
* Verify the following information:
`Host: github.com` - `Repository path: /user/ort-12b-taller1.git` - `Protocol: https`
* Authenticate with your Github account in the Authentication area and **_NEXT_**
* **Note**: If you had an issue with Authentication to git or SSL certificate, do this: open Powershell as Administrator and execute this: `git config --global http.sslVerify false` then repeat the Clone Repository process.



# Branch selection
* Both option must be selected **desa** and **master**

# Local Destionation
* Directory: Must be the same that Eclipse workspace
* Initial branch: **Must be desa**

**Finish**

# Import project
* Select **Import** option from _File_
* Select **Project from Git** option into _Git_ folder. **Next**
* Select **Existing local repository** option. **Next**
* Must be a folder with the repository name: **ort-12b-taller**. Select it and **Next**
* Select **Import existing Eclipse projects** option. **Next**
* Select the projects. 

**Finish**
