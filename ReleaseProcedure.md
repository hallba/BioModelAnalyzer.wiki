# Releasing BMA to the Azure Website from UCL

## Prior to release:
* Agree staging release and production release dates, with a week between them to allow for acceptance testing.
* Update the [Release Notes](https://github.com/hallba/BioModelAnalyzer/blob/master/src/bma.client/ReleaseNotes.html)

## Steps for a release:
1. Ensure you have the target version ready and built on your machine. Ensure it builds and runs with these scripts:

> .\PrepareRepository.ps1

> .\build.ps1

> .\run.ps1

The run script will start a local client/server version on [local host 8224.](http://localhost:8224/)

2. You also want to make that the client and server builds run. To do this:
 - Open sln/BackendFunctions/BackendFunctions.sln
 - Run (ctrl-F5) BackendFunctions in Release mode.
 - Open sln/bmaclient/bmaclient.sln
 - Run (ctrl-F5) bma.client in Release mode.
 - The client is hosted on [localhost 33584](http://localhost:33584/)
 - The server will run on 7071, yu can check it is running with: [TestAPI](http://localhost:7071/api/ServerVersion)


2. Run the 3 release prepration scripts to make sure the correct version numbers are in all the files. For each of these files, the top few lines contain user inputs where you need to amend your working directory, and also update the version to the release version.


> deployment>.\PrepareClient.ps1

> deployment>.\PrepareServer.ps1

> deployment>.\PrepareStandalone.ps1
![Release Updates](https://github.com/hallba/BioModelAnalyzer/blob/master/deployment/ReleaseUpdates.png)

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
7. There are 3 scripts to specifically prepare the release portion. They are ps1 scripts that call upon python scripts for some file manipulation.
* Navigate to /deployment/
* Open PrepareClient.ps1
* At the top there are some user params - change directories as necessary, but most importantly change the release version. The script will update the release version in all the necessary places.

### Testing the release

### Pushing the release to staging

### Acceptance testing

### Pushing the release to production



