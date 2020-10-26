These are instructions to create a new release of METplus.

Pre-conditions:
* Host on which you are creating a release must have doxygen installed
* Your conda environment has sphinx, sphinx-rtd-themes, and sphinx-gallery
* You are working in the 'develop' branch (except when building docs)

# Scheduled Release Steps:
* [Checkout develop branch](#Checkout-develop-branch)
* [Update version number to match this release](#Update-version-number-to-match-this-release)
* [Update Release Notes](#Update-Release-Notes)
* [Update web documentation](#Update-web-documentation)
* [Update Docker build hook file](#Update-docker-build-hook-file)
* ~~[Regenerate sample data tarballs](#Regenerate-sample-data-tarballs)~~
* ~~[Update Travis test scripts with new tarball names](#Update-Travis-test-scripts-with-new-tarball-names)~~
* ~~[Update MET config files](#Update-MET-config-files)~~
* ~~[Update METplus config files](#Update-METplus-config-files)~~
* [Create release branch](#Create-release-branch)
* [Update README](#Update-README)
* [Push release branch](#Push-release-branch)
* [Create release on GitHub](#Create-release-on-GitHub)
* [Change version number in develop branch](#Change-version-number-in-develop-branch)
* [Clean up old branches and tags](#Clean-up-old-branches-and-tags)

If creating major/minor release (not beta or rc):
* [Change the default branch](#Change-the-default-branch)

# Bugfix Release Steps:
* [Checkout develop branch](#Checkout-develop-branch)
* [Update version number to match this release](#Update-version-number)
* [Update web documentation](#Update-web-documentation) (If applicable)
* [Create release on GitHub](#Create-release-on-GitHub)
* [Change version number in develop branch](#Change-version-number-in-develop-branch)
* [Clean up old branches and tags](#Clean-up-old-branches-and-tags)

## Checkout develop branch
These instructions assume you are starting from the develop branch of the METplus repository. Clone the repository and switch to the develop branch.

Using SSH:
```
git clone --branch develop git@github.com:dtcenter/METplus
```

Using HTTP:
```
git clone --branch develop https://github.com/dtcenter/METplus
```

If you have already cloned the repository locally, switch to the develop branch and run a git pull command to ensure that you have all of the latest changes for the branch:

```
cd METplus
git checkout develop
git pull
```

## Update version number to match this release
* As of MET v3.0, the file is located at **docs/version** (in earlier releases, the file was located at doc/version)
* The version should currently match the upcoming release with _-dev_ added to the end like X.Y-betaZ-dev, i.e. 4.0-beta1-dev
* **Remove -dev from the end**

### Additional information:
Starting with 3.1 we have changed the way we update the versions. 

Previously we added -dev to the end of the version in the develop branch after we create a new release, signifying that there is new development since that release.

Now after cutting a release, the version in develop will reflect the beta version of the next release. After creating 3.1, the version number for develop should be changed to 4.0-beta1-dev, unless it is known that we will be releasing 3.2. In that case, we will update the version to 3.2-beta1-dev. 4.0-beta1-dev means we are developing (-dev) towards the 4.0-beta1 release.

If creating a beta release, i.e. 4.0-beta1, we will change the develop version to 4.0-beta2-dev.

## Update Release Notes
* You can refer to the GitHub Issues page to see what has changed for this release. Sort by Project, i.e. METplus-X.Y-beta1
* Update **docs/Users_Guide/release-notes.rst**
* For a major release (X.0), remove previous version's release notes, i.e. for 3.0 release, remove all 2.Y notes and start 3.0 section


## Update web documentation
* Refer to the Contributor's Guide for instructions on how to build the documentation: https://dtcenter.github.io/METplus/develop/Contributors_Guide/add_use_case.html#build-the-documentation
* Build the documentation with the correct conda environment by entering the docs directory and running **./build_docs.py**
* In another directory, checkout the gh-pages branch of repository

If major/minor release (not beta or rc):
* Create a new directory in the gh-pages branch for the release appending a "v" to the front, i.e. vX.Y
* Put all contents of docs/_build/html into the directory
* Update versions.json to add the new directory name
* Update symbolic link for 'latest' to point to new version
* Commit changes and push to GitHub
* Verify that documentation appears in the pull-down and latest points to the new version on the web: [https://dtcenter.github.io/METplus](https://dtcenter.github.io/METplus)

If beta or rc release:
* On the gh-pages branch, remove all contents of develop directory
* Put all contents of docs/_build/html into the develop directory
* Commit changes and push to GitHub


## Update Docker Build Hook File
Note: This step will eventually be automated. These steps can be deprecated after that happens.
* File is found at **ci/docker/hooks/build** as of METplus 4.0 (previously found at internal_tests/docker/hooks/build)
* If this is a major/minor release (X.Y without beta, rc, etc.) then update the MET_BRANCH value to the corresponding MET Docker image tag, i.e. for METplus 3.1 release, MET_BRANCH=**9.1**
* If not a major/minor release, ensure that MET_BRANCH is set to develop.


## Create release branch
* Create a branch from the develop branch that corresponds to the release and push the branch to GitHub.
For release X.Y-betaZ, run the following commands (for bash, use setenv for first command if using csh):

```
release_branch=main_vX.Y-betaZ

cd METplus
git checkout develop
git pull
git checkout -b $release_branch
```

## Update README
If cutting a major/minor release (not beta or rc) update the README.md file in the top level of the repository.
* Change 'METplus_develop' to replace develop with the release branch name, i.e. 'METplus_main_v4.0'
* Change 'METplus-develop' to replace develop with the release branch name, i.e. 'METplus-main_v4.0'
* Change 'branch=develop' to replace develop with the release branch name, i.e. 'branch=main_v4.0'

## Push release branch
Push the release branch to GitHub:

```
release_branch=main_vX.Y-betaZ

git push origin $release_branch
```

## Create release on GitHub
* Go to Releases on GitHub and click 'Draft a new release'
* Set tag based on version starting with '**v**', i.e. vX.Y, vX.Y-betaZ or v.X.Y.Z (bugfix)

**_Q: What do you do if someone has already created a tag with the name you want to use???_**

* Set branch name to main_vX.Y-betaZ

**_Q: There is already a Target: main_v4.0_beta1, will this cause a problem???_**

* Choose release name (i.e. METplus-X.Y, METplus-X.Y-betaZ or METplus-X.Y.Z)
* Add release notes from METplus User's Guide to notes section
* **(Skip until PDF of User's Guide is ready)** Attach METplus User's Guide PDF
* Add link to https://dtcenter.ucar.edu/dfiles/code/METplus/METplus_Data and add a note to instruct users to use sub-directory corresponding to this release, i.e. v4.0)

## Change default branch on GitHub 
**Do this for a major/minor release only (not beta or rc releases)**
* Change the default branch to the new main_vX.Y branch:
`https://github.com/NCAR/METplus` ->
`Settings` -> `Branches` tab on left -> change the drop down to new branch

## Change version number in develop branch
Change **docs/version** value to the next release after this one with _-dev_ added to the end.
Releases will loosely following these names, but are subject to change:

```
Release Version => New Develop Version
--------------------------------------
X.Y-beta1       => X.Y-beta2-dev
X.Y-beta2       => X.Y-beta3-dev
X.Y-beta3       => X.Y-rc1-dev
X.Y-rc1         => X.Y-dev
X.Y             => (X+1).0-beta1-dev
```

# Old information:
## ~~Regenerate sample data tarballs~~
We have a new method of adding new sample data for new use cases, so we don't need to do anything for this step anymore. More information on adding new data can be found [here](https://dtcenter.github.io/METplus/Contributors_Guide/add_use_case.html).

Currently we keep all sample data tarballs on kiowa in /d1/projects/METplus/METplus_Data. Each tarball is extracted into this directory. Each use case directory corresponds to a directory with the same name and a tarball. New sample input data will be put into the directories. There is a README file in this directory that lists changes to the files in these directories. Review this list to make sure tarballs corresponding to all added/changed files have been re-created and uploaded to the [METplus Releases](https://github.com/NCAR/METplus/releases) page. If needed, create new tarballs and update the README file with the changes.

1. Ensure all new tarballs are attached to the release if needed:

* Before a beta release, i.e. 3.1-beta2, check if there are any new tarballs associated with that release are available or need to be generated. If there are any, attach them as assets to the release.

* Before a minor release, i.e. 3.1, check if any tarballs have -betaX in the name. If so, create a minor release versions (if it doesn't already exist) and attach them to the release.

* Before a major release, i.e. 4.0, regenerate all tarballs and attach them to the release.

2. Update the Sample Input Data section of the release notes with any paths to the tarballs that should be changed to the new path.

3. Remove old sample data tarballs that are no longer relevant (they should be attached to some release and still available).

## ~~Update MET config files~~
Previously we would update the MET config files in the METplus repository (parm/met_config directory) to match the default values of the next release of MET. However, we have changed how we handle default values in MET config files. The latest few wrappers have adopted a new paradigm where we only set MET config variables if specified in the METplus config. If not, the default value in the MET config file is used.

Update MET config files in the METplus repository (met_config directories) to match next release of MET
* This is only done if there is also a new version of MET that corresponds to this release
* Refer to the latest MET release shared config directory i.e. met-8.0/share/met/config
* Compare each MET config file in the repository (in parm/use_cases/model_applications and parm/use_cases/met_tool_wrapper) to the default shared configs
* Add any default values from the shared config that are not listed in the config files in the repository
* Update the commented-out version number at the bottom of the file to reflect the version of MET you used
    * If you are migrating to met-v9.0 and met-v8.1 was the previous version:
        * running `grep -ir V8.1 *` from the parm/use_cases/model_applications and parm/use_cases/met_tool_wrapper directories will indicate which MET config files are still set to the previous MET release.
        * replace with the appropriate version:  e.g. `version = "V9.0";` would replace `version = "V8.1";` in the MET config files identified by running the grep command

## ~~Update Travis test scripts with new tarball names~~
No longer needed.

Files under ci/travis_jobs, i.e. test_use_cases_model_applications.sh and test_use_cases_met_tool_wrapper.sh, contain variables to define the location of the sample data tarballs. Any tarball that contains -betaX should be updated to reflect a stable version (check both directory and filename!). These are currently in each script but will likely be moved into a common file.

## ~~Update METplus config files~~
This is no longer needed because any changes are reviewed in pull requests to ensure new variables are documented properly.
### Review wrappers to make sure all configs read are documented
* Most wrappers have a create_c_dict function towards the top of the class that reads from the config and populates a dictionary to be used in the wrapper. This is a good reference to see which config variables are being used.
* All wrappers now name the config object 'config' so searching for 'self.config' or 'config.get' is a good way to see other instances in the wrappers where config variables are used.
### Run internal_tests/METplus_conf_util.py to see if any new conf items have been added
* Run 'python internal_tests/METplus_conf_util.py check' to see differences
* Run 'python internal_tests/METplus_conf_util.py update' to update static file with changes
* Note this utility parses the parm directory to see which config variables are current being used. This is useful to see which deprecated config variables need to be removed from the parm directory and which new configs should be added as defaults.

## Clean up old branches and tags
* Go to https://github.com/dtcenter/METplus/branches
* Clean up stale branches that are no longer needed
* Send email or Slack message to remind other team members to review and remove old branches if you are unsure if any branches can be removed
* If creating beta1 release, remove any beta release tags from previous major/minor version.