These are instructions to create a new release of METplus.

### Steps:
* Update version number
* Update METplus User's Guide
* Merge develop branch into master branch and reconcile any conflicts
* Create release on GitHub with tag that corresponds to the release (i.e. 2.0.3)

### Update version number
For now, I created a text file in doc directory called 'version' that contains the version number (i.e. 2.0.3)

We need to update the instructions here to have a set process for updating the version number.
Maybe develop branch will have 2.0.2-dev until we create a release, then the code tagged in the release has 2.0.3 and we update develop branch to have 2.0.3-dev so we can discern a stable release version from code that is under development. We should also have bugfix releases documented this way. 

### Update METplus User's Guide
* Update top level file to show latest release number and date of the release
* Update Foreword file with release notes (change list)
* For a major release, remove previous version's release notes, i.e. for 3.0 release, remove all 2.0 notes and start 3.0 section

### Merge develop branch into master branch and reconcile any conflicts
git clone http://github.com/NCAR/METplus
git checkout develop
git checkout master
git merge develop

### Create release on GitHub with tag that corresponds to the release (i.e. 2.0.3)
* Attach METplus User's Guide PDF
* Attach sample data tarballs
* Add release notes from METplus User's Guide to notes section