### GitHub Repository

### For Users   

## Downloading a release from the GitHub web-page:
1.  Click on the link 'Releases' link below the solid blue line near the top of the main NCAR/METplus web page and save the sample data, source code, and instructions.

2. Copy the source code (either .zip or .tar.gz) to your desired location.

3. Uncompress the source code:

   unzip <file.zip> 

   or tar xvfz <file.tar.gz>

4.  Copy the sample_data.tar.gz to the METplus/ directory

5.  Uncompress the sample_data.tar.gz: tar xvfz sample_data.tar.gz 

##  From the command-line
1.  Create a GitHub account if you don't already have one. 

2.  On your local machine/host, cd to the directory where you wish to store the source code.  

3.  On the command line, enter the following:  

    git clone https://github.com/NCAR/METplus  

    enter your username and password.  The source code should appear under the METPlus directory.
    
    NOTE:  if you are trying to check out a branch, use:

    git clone -b <branch-name> --single-branch https://github.com/NCAR/METplus 

4. To update your local copy:
    cd /path/to/METplus

    git pull


### For Contributors
1. Fork a copy of the NCAR/METplus code into your own GitHub repo, then clone from your GitHub repo to your local machine and make any changes. 

2. When you want to save your work in progress, you can check into your GitHub repo.

3. When everything is working satisfactorily, you can do a pull request to the NCAR/METplus repo. 

Diagram outlining GitHub process for developers:  
[https://github.com/NCAR/METplus/blob/master/doc/wiki_contents/diagrams/GitHub_process.png](https://github.com/NCAR/METplus/blob/master/doc/wiki_contents/diagrams/GitHub_process.png)

### Summary of Process:
* Keep the METplus code in your repo in sync with the NCAR/METplus code by doing the following:

1) Log into your GitHub account

2) Fork the NCAR/METplus repository into your own GitHub repo/account

* Go to https://github.com/NCAR/METplus and click on 'fork' button in the upper right hand corner of the page, indicate where you'd like to fork this

3) Clone your GitHub repo's METplus code into your local host/work area:

   * _**mkdir**_ then _**cd**_ to directory where you wish to store this code

   * on the command line, enter '_**git clone <url of your GitHub repo where METplus exists>**_'

      for example: _**git clone https://github.com/your_repo_name/METplus**_

    * now I have the METplus code that I recently forked from the NCAR/METplus repo under the directory I created

4) Set up your GitHub repo to sync with the NCAR/METplus repo by doing a remote add:   
   * verify that you have your origin set to your GitHub METplus repo by entering the following:  

     **cd to METplus**  
 
       _**git remote -v**_

   * you should see something like the following:  
      origin  https://github.com/your_repo_name/METplus.git (fetch)  
      origin  https://github.com/your_repo_name/METplus.git (push)  
 
      perform **git remote add upstream https://github.com/NCAR/METplus**

 

   * perform _**git remote -v**_ again, now you should see something like the following:  
      origin  https://github.com/your-user-name/METplus.git (fetch)  
      origin  https://github.com/your-user-name/METplus.git (push)  
      upstream        https://github.com/NCAR/METplus.git (fetch)  
      upstream        https://github.com/NCAR/METplus.git (push)  

* To incorporate any new changes from the NCAR/METplus repo into your METplus repo, enter the following from the   
  command line in your local working METplus repo:  
     *  _**git pull upstream master**_  

       _**Aside: From an explanation on Stack Overflow:**_ 
> 
                    git pull = git fetch followed by git merge  
                    git fetch updates your remote-tracking branches under refs/remotes/<remote>/. This  
                    operation never changes any of your own local branches under refs/heads, and is safe to do  
                    without changing your working copy.
                    ...
                    A git pull is what you would do to bring a local branch up-to-date with its remote version,  
                    while also updating your other remote-tracking branches. 
    
* Checking in your code to your local repo :  
      * _**git commit**_ (then make comments following this convention)  
      * _**git push origin master**_ (git push will suffice for subsequent pushes,   
        now your changes appear in your GitHub repo)

 

Push your change from your GitHub repo/local workspace to the upstream GitHub repo (NCAR/METplus): 
* _**git push upstream master**_:    
   First line is what appears in the subject line, so make this a brief description  
   Skip a few lines and the second section is more detailed.  A couple of sentences will suffice  
   Optional Third section (skip a few lines): Paragraph(s) of details

 
# Useful Git References:

From James McCreight (WRF-Hydro team) this is a good write-up on best practices for collaboration on GitHub:  
https://docs.google.com/document/d/1DxsViogPdA0uObHgNx4YFKd4ClC-m9UFcX0rO-ZJTY0/edit?pli=1#heading=h.g4dgc8a6erna

 

A good blog on a git branching model:  
http://nvie.com/posts/a-successful-git-branching-model/