# Releasing BMA to the Azure Website from UCL

<details>
  <summary>Prior to release:</summary>
  
 * Agree staging release and production release dates, with a week between them to allow for acceptance testing.
 * Update the [Release Notes](https://github.com/hallba/BioModelAnalyzer/blob/master/src/bma.client/ReleaseNotes.html)
</details>


***

<details>
  <summary>Create the release:</summary>

* Ensure you have the target version ready and built on your machine. Ensure it builds and runs with these scripts:

> .\PrepareRepository.ps1

> .\build.ps1

> .\run.ps1

  - The run script will start a local client/server version on [local host 8224.](http://localhost:8224/)

* You also want to make that the client and server builds run. To do this:
  - Open sln/BackendFunctions/BackendFunctions.sln
  - Run (ctrl-F5) BackendFunctions in Release mode.
  - Open sln/bmaclient/bmaclient.sln
  - Run (ctrl-F5) bma.client in Release mode.
  - The client is hosted on [localhost 33584](http://localhost:33584/)
  - The server will run on 7071, you can check it is running with: [TestAPI](http://localhost:7071/api/ServerVersion)


* Run the 3 release prepration scripts to make sure the correct version numbers are in all the files. For each of these files, the top few lines contain user inputs where you need to amend your working directory, and also update the version to the release version. The scripts automatically insert the version numbers in the appropriate files.

![Release Updates](https://github.com/hallba/BioModelAnalyzer/blob/master/deployment/ReleaseUpdates.png)

> deployment>.\PrepareClient.ps1

> deployment>.\PrepareServer.ps1

> deployment>.\PrepareStandalone.ps1
  
</details>

***

## Create the release:
* Ensure you have the target version ready and built on your machine. Ensure it builds and runs with these scripts:

> .\PrepareRepository.ps1

> .\build.ps1

> .\run.ps1

  - The run script will start a local client/server version on [local host 8224.](http://localhost:8224/)

* You also want to make that the client and server builds run. To do this:
  - Open sln/BackendFunctions/BackendFunctions.sln
  - Run (ctrl-F5) BackendFunctions in Release mode.
  - Open sln/bmaclient/bmaclient.sln
  - Run (ctrl-F5) bma.client in Release mode.
  - The client is hosted on [localhost 33584](http://localhost:33584/)
  - The server will run on 7071, you can check it is running with: [TestAPI](http://localhost:7071/api/ServerVersion)


* Run the 3 release prepration scripts to make sure the correct version numbers are in all the files. For each of these files, the top few lines contain user inputs where you need to amend your working directory, and also update the version to the release version. The scripts automatically insert the version numbers in the appropriate files.

![Release Updates](https://github.com/hallba/BioModelAnalyzer/blob/master/deployment/ReleaseUpdates.png)

> deployment>.\PrepareClient.ps1

> deployment>.\PrepareServer.ps1

> deployment>.\PrepareStandalone.ps1


## Tag the release
* Check in all code
* Pull to master
* Tag the version - from the git command line:
> git tag v1.13.2 (or whatever version)

> git push origin --tags
* Create a "release" through the github web interface
  - On the [Releases](https://github.com/hallba/BioModelAnalyzer/releases) page Draft a new release
  - Create it from the tag and the code is automatically attached

* Add the msi file to the candidate release. the msi file was build by the script PrepareStandalone.ps1 and can be found in the directory:
  - src/bma.client.installer/bma.install.msi
  - Check the timestamp is as you expect.
* Drag this into the Assets section of your release notes on the github website.

## Testing the release
* Check the bma.install.msi works
  - First uninstall the existing one (if it is a later version of the one installed it is fine but if you have been testing it may not be).
  - dbl-click on src/bma.client.installer/bma.install.msi
  - The application will run on [local host 8224](http://localhost:8224/)
* The Client/Server should work, in release, as per the instructions in "Create the Release".
* All versions - standalone and Client/Server should be acceptance tested with the following tests (##TODO##)

## Pushing the release to staging
**!!! Make sure you use the test versions of the publish profiles !!!**
### First the server 
* Open BioModelAnalyzer/sln/BackendFunctions/BackendFunctions.sln
* Go to the Publish page -> Build/Publish BackendFunctions
* Obtain the publish profile credentials either from Azure, or from the private UCL repository BmaCredentials. 

>BmaCredentials/PublishProfiles/bmafunctionscoretest.PublishSettings

* The file should be changed to use "Web Deploy.pubxml" (it comes as Zip deploy by default).
* Press the "Publish" button.
* Once it says "successfully published, check this is correct with the function: [ServerVersion](https://bmafunctionscoretest.azurewebsites.net/api/ServerVersion)

### Finally the client (which includes the standalone version).
* Open BioModelAnalyzer/sln/bmaclient/bmaclient.sln
* Go to the Publish page -> Build/Publish bma.client
* Obtain the publish profile credentials either from Azure, or from the private UCL repository BmaCredentials. 

>BmaCredentials/PublishProfiles/bmainterfacetest.PublishSettings

* The file should be changed to use "Web Deploy.pubxml" (I think this is the default for this one).
* Press the "Publish" button.
* It automatically opens the client web api: [Staging BMA](https://bmainterfacetest.azurewebsites.net/)
* This will overwrite a config file with the publically available file for standalone testing in the public github repo. The UCL credentials are in the private UCL repository:
>BmaCredentials/WebConfigs/staging_web.config
* Copy over the contents of this file onto the web.config file on the Azure server: Dashboard/bmainterfacetest/App Server Editor (preview) (press Go)
  - onto the file Web.config (it saves automatically).

**Assuming all is well in acceptance testing, this same build will simply be pushed to production in 1 week with no further changes.**

## Acceptance testing #1: Staging
* The staging version can be found here: [BMA Staging](https://bmainterfacetest.azurewebsites.net/)
* Users emailed to inform about the release, with a request to feedback any problems within 1 week.


## Pushing the release to production
Very similar to the push to staging, but **!!! make sure you use the production versions of the publish profiles !!!**
### First the server 
* Open BioModelAnalyzer/sln/BackendFunctions/BackendFunctions.sln
* Go to the Publish page -> Build/Publish BackendFunctions
* Obtain the publish profile credentials either from Azure, or from the private UCL repository BmaCredentials. 

>BmaCredentials/PublishProfiles/bmafunctionscore.PublishSettings

* The file should be changed to use "Web Deploy.pubxml" (it comes as Zip deploy by default).
* Press the "Publish" button.
* Once it says "successfully published, check this is correct with the function: [ServerVersion](https://bmafunctionscore.azurewebsites.net/api/ServerVersion)

### Finally the client (which includes the standalone version).
* Open BioModelAnalyzer/sln/bmaclient/bmaclient.sln
* Go to the Publish page -> Build/Publish bma.client
* Obtain the publish profile credentials either from Azure, or from the private UCL repository BmaCredentials. 

>BmaCredentials/PublishProfiles/bmainterface.PublishSettings

* The file should be changed to use "Web Deploy.pubxml" (I think this is the default for this one).
* Press the "Publish" button.
* It automatically opens the client web api: [Production BMA](https://biomodelanalyzer.org/)
* This will overwrite a config file with the publically available file for standalone testing in the public github repo. The UCL credentials are in the private UCL repository:
>BmaCredentials/WebConfigs/production_web.config
* Copy over the contents of this file onto the web.config file on the Azure server: Dashboard/bmainterface/App Server Editor (preview) (press Go)
  - onto the file Web.config (it saves automatically).

## Acceptance testing #2: Production
**A sanity check to be performed for final acceptance testing**
##TODO## release confirmed by email?




