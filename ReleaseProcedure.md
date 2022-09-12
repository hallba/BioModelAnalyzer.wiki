# Releasing BMA to the Azure Website from UCL

### Prior to release:
* Agree staging release and production release dates, with a week between them to allow for acceptance testing.
* Update the [Release Notes](https://github.com/hallba/BioModelAnalyzer/blob/master/src/bma.client/ReleaseNotes.html)


### Steps for a release:

1. Check in all code
2. Pull to master
3. Tag the version - from the git command line:
>   > git tag v1.13.2 (or whatever version)
>   > git push origin --tags
4. Create a "release" through the github web interface
* On the [Releases](https://github.com/hallba/BioModelAnalyzer/releases) page Draft a new release
* Create it from the tag and the code is automatically attached
Put int he rlease notes

5. For the release build, get a completely clean pull from this tag from github.
>  >git checkout tags/v1.13.2

