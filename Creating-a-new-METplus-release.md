These are instructions to create a new release of METplus.

### Scheduled Release Steps:
* Update version number in the file named 'version'
    * This file's purpose is to help identify the version of the release 
    * In earlier releases, this is located in the doc directory
    * As of MET v3.0, the file is located in the docs directory
* Update MET version in Docker build hook file
* Update .travis.yml to use tag name for the release
* Regenerate sample data tarballs
* Update Travis test scripts with new tarball names
* Update MET config files in the METplus repository (met_config directories) to match next release of MET
    * Question: Do we still want to do this step? The latest few wrappers have adopted a new paradigm where we only set MET config variables if specified in the METplus config. If not, the default value in the MET config file is used. Instead of updating these configs with new defaults, we could add/update a line in the config file to note the location of the default MET config file relative to the MET_INSTALL_DIR?
* Update METplus config files
* Update METplus User's Guide
* ~~Merge develop branch into master_vX.Y branch and reconcile any conflicts~~
* Duplicate develop branch into master_vX.Y branch
* Update MET_BRANCH in internal_tests/docker/hooks/build to MET release tag (After MET release has been created)
* Create release on GitHub with tag that corresponds to the release (i.e. 2.0.3)
    * Consider modifying latest existing beta release to create stable release (unless new sample data tarballs need to be uploaded).
* Add latest release notes to wiki page that contains all release notes history
    * Question: Are we going to change the location of the release notes? Changes were suggested for MET.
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
For now, I created a text file in doc directory called 'version' that contains the version number (i.e. 2.0.3). We should consider moving to setting version number with __version__ to match functionality other python packages (allowing import metplus; metplus.__version__ to get version number).

Starting with 3.1 we have changed the way we update the versions. 

Previously we added -dev to the end of the version in the develop branch after we create a new release, signifying that there is new development since that release.

Now after cutting a release, the version in develop will reflect the beta version of the next release. After creating 3.1, the version number for develop should be changed to 4.0-beta1-dev, unless it is known that we will be releasing 3.2. In that case, we will update the version to 3.2-beta1-dev. 4.0-beta1-dev means we are developing (-dev) towards the 4.0-beta1 release.

If creating a beta release, i.e. 4.0-beta1, we will change the develop version to 4.0-beta2-dev. 

### Update MET version in Docker build hook file

Currently at internal_tests/docker/hooks/build (will eventually move into ci directory)
Update the MET_BRANCH value to the corresponding MET Docker image tag, i.e. for METplus 3.1 release, MET_BRANCH=9.1

### Update .travis.yml to use tag name for the release

Need to change:
* DOCKERHUB_USER_TAGNAME=**version** where **version** is METplus version, i.e. **v3.1**
* Change DOCKERHUB_USE_DEFAULT=false to use user repo and tagname (check that this works!)

### Regenerate sample data tarballs
Currently we keep all sample data tarballs on kiowa in /d1/projects/METplus/METplus_Data. Each tarball is extracted into this directory. Each use case directory corresponds to a directory with the same name and a tarball. New sample input data will be put into the directories. There is a README file in this directory that lists changes to the files in these directories. Review this list to make sure tarballs corresponding to all added/changed files have been re-created and uploaded to the [METplus Releases](https://github.com/NCAR/METplus/releases) page. If needed, create new tarballs and update the README file with the changes.

1. Ensure all new tarballs are attached to the release if needed:

* Before a beta release, i.e. 3.1-beta2, check if there are any new tarballs associated with that release are available or need to be generated. If there are any, attach them as assets to the release.

* Before a minor release, i.e. 3.1, check if any tarballs have -betaX in the name. If so, create a minor release versions (if it doesn't already exist) and attach them to the release.

* Before a major release, i.e. 4.0, regenerate all tarballs and attach them to the release.

1. Update the Sample Input Data section of the release notes with any paths to the tarballs that should be changed to the new path.

1. Remove old sample data tarballs that are no longer relevant (they should be attached to some release and still available).

### Update Travis test scripts with new tarball names
 Files under ci/travis_jobs, i.e. test_use_cases_model_applications.sh and test_use_cases_met_tool_wrapper.sh, contain variables to define the location of the sample data tarballs. Any tarball that contains -betaX should be updated to reflect a stable version (check both directory and filename!). These are currently in each script but will likely be moved into a common file.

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