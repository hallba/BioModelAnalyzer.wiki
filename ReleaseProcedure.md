# Releasing BMA to the Azure Website from UCL

## Prior to release:
* Agree staging release and production release dates, with a week between them to allow for acceptance testing.
* Update the [Release Notes](https://github.com/hallba/BioModelAnalyzer/blob/master/src/bma.client/ReleaseNotes.html)


## Steps for a release:
### Tagging the version
1. Check in all code
2. Pull to master
3. Tag the version - from the git command line:
> git tag v1.13.2 (or whatever version)

> git push origin --tags
4. Create a "release" through the github web interface
* On the [Releases](https://github.com/hallba/BioModelAnalyzer/releases) page Draft a new release
* Create it from the tag and the code is automatically attached
5. For the release build, get a completely clean pull from this tag from github.
> git checkout tags/v1.13.2

&nbsp;&nbsp;&nbsp;(This will be disassociate from github - you need to reattach it to a branch if you want to make any changes.)

### Building the version
6. Now build the project, firstly preparing and building the project generally.
> BioModelAnalyzer> .\PrepareRepository.ps1

> BioModelAnalyzer> .\build.ps1

&nbsp;&nbsp;&nbsp; These scripts will allow you to run BMA locally, you can check this with:

> BioModelAnalyzer> .\run.ps1

### Preparing the release
7. There are 3 scripts to specifically prepare the release portion

### Testing the release

### Pushing the release to staging

### Acceptance testing

### Pushing the release to production



