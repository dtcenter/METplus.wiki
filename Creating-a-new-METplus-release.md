These are instructions to create a new release of METplus.

### Scheduled Release Steps:
* Update version number in the file named 'version'
    * This file's purpose is to help identify the version of the release 
    * In earlier releases, this is located in the doc directory
    * As of MET v3.0, the file is located in the docs directory
* Update MET config files in the METplus repository (met_config directories) to match next release of MET
* Update METplus config files
* Update METplus User's Guide
* ~~Merge develop branch into master_vX.Y branch and reconcile any conflicts~~
* Duplicate develop branch into master_vX.Y branch
* Regenerate sample data tarballs
* Update MET_BRANCH in internal_tests/docker/hooks/build to MET release tag (After MET release has been created)
* Create release on GitHub with tag that corresponds to the release (i.e. 2.0.3)
* Add latest release notes to wiki page that contains all release notes history
* Change version number for develop branch to "next release"-beta1-dev (i.e. dev = 2.1-beta1-dev if released 2.0.3)
* Change the default branch to the new master_vX.Y branch
* Clean up old branches and tags that are no longer needed

### Bugfix Release Steps:
* Update version number
* Merge bugfix branch into master_vX.Y branch and reconcile any conflicts
* Create release on GitHub with tag that corresponds to the release (i.e. 2.0.3)
* Add latest release notes to wiki page that contains all release notes history
* Clean up old branches and tags that are no longer needed

### Update version number
For now, I created a text file in doc directory called 'version' that contains the version number (i.e. 2.0.3)

We need to update the instructions here to have a set process for updating the version number.
Maybe develop branch will have 2.0.2-dev until we create a release, then the code tagged in the release has 2.0.3 and we update develop branch to have 2.0.3-dev so we can discern a stable release version from code that is under development. We should also have bugfix releases documented this way. 

### Update MET config files in the METplus repository (met_config directories) to match next release of MET
* This is only done if there is also a new version of MET that corresponds to this release
* Refer to the latest MET release shared config directory i.e. met-8.0/share/met/config
* Compare each MET config file in the repository (in parm/use_cases/model_applications and parm/use_cases/met_tool_wrapper) to the default shared configs
* Add any default values from the shared config that are not listed in the config files in the repository
* Update the commented-out version number at the bottom of the file to reflect the version of MET you used
    * If you are migrating to met-v9.0 and met-v8.1 was the previous version:
        * running `grep -ir V8.1 *` from the parm/use_cases/model_applications and parm/use_cases/met_tool_wrapper directories will indicate which MET config files are still set to the previous MET release.
        * replace with the appropriate version:  e.g. `version = "V9.0";` would replace `version = "V8.1";` in the MET config files identified by running the grep command

### Update METplus config files
#### Review wrappers to make sure all configs read are documented
* Most wrappers have a create_c_dict function towards the top of the class that reads from the config and populates a dictionary to be used in the wrapper. This is a good reference to see which config variables are being used.
* All wrappers now name the config object 'config' so searching for 'self.config' or 'config.get' is a good way to see other instances in the wrappers where config variables are used.
#### Run internal_tests/METplus_conf_util.py to see if any new conf items have been added
* Run 'python internal_tests/METplus_conf_util.py check' to see differences
* Run 'python internal_tests/METplus_conf_util.py update' to update static file with changes
* Note this utility parses the parm directory to see which config variables are current being used. This is useful to see which deprecated config variables need to be removed from the parm directory and which new configs should be added as defaults.

### Update METplus User's Guide
* Update top level file to show latest release number and date of the release
* Update Foreword file with release notes (change list)
* For a major release, remove previous version's release notes, i.e. for 3.0 release, remove all 2.0 notes and start 3.0 section

### Merge develop branch into master_v.X.Y branch and reconcile any conflicts
NOTE: Instructions must be changed to use master_vX.Y branch instead of master. Review these steps carefully as they have not been executed before!
* **For a non bug fix release**
* change branch to develop  - `git checkout develop`
* create new master branch - `git checkout -b master_vX.Y`
* push to github - `git push origin master_vX.Y`
* **For a bug fix or other release**
* Get the repository and merge develop into master_vX.Y

`git clone http://github.com/NCAR/METplus METplus-2.0.3`

`cd METplus-2.0.3`

`git merge origin/develop`

* You will need to resolve any conflicts that arise and commit the changes.
* Run tests to ensure merge didn't break any functionality (We need to refine this process so everyone can run all of the tests.)
* Publish master to GitHub by running git push origin master_v2.0

`git push origin master_v2.0`

* Bring develop branch up to date

`git checkout develop`

`git merge master_v2.0`

* Update doc/version to be 2.1-beta1-dev do distinguish released version from develop

`emacs doc/version`

`git add doc/version`

`git commit -m "Update version to 2.1-beta1-dev to distinguish release from version with new development"`

* Push changes to develop branch

`git push origin develop`


### Regenerate sample data tarballs
Currently we keep all sample data tarballs on eyewall in /d1/METplus_Data. Each tarball is extracted into this directory. Each use case directory corresponds to a directory with the same name and a tarball. New sample input data will be put into the directories. Before a release, remove the sample data tarballs and regenerate them from the directories to ensure all new data files make it into the release. We should include the version number of the new release in the tarball name for clarity, i.e. sample_data-grid_to_grid-2.2.tgz. If including met_data (only needed for an in-person tutorial as of now), include the version of MET that corresponds to the data, i.e. sample_data-met_data-8.1.tgz.

### Create release on GitHub with tag that corresponds to the release (i.e. 2.0.3)
* Go to Releases on GitHub and click 'Draft a new release'
* Set tag based on version (i.e. v2.0.3)
* Set branch name to master_vX.Y
* Choose release name (i.e. METplus-2.0.3)
* Add release notes from METplus User's Guide to notes section (export as PDF (pdflatex)
* Attach METplus User's Guide PDF
* Attach sample data tarballs
* Change default branch on github to the new master_vX.Y branch
`https://github.com/NCAR/METplus` ->
`Settings` -> `Branches` tab on left -> change the drop down to new branch


### Add latest release notes to wiki page that contains all release notes history
https://github.com/NCAR/METplus/wiki/Release-Notes