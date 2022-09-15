# Tracking usage of BMA

The use of BMA is logged in the storage account **bmacomputefunc18**, and within that in the table **ClientActivity**.

This data can be browsed by downloading the application Microsoft Azure Storage Explorer: [Storage Explorer](https://docs.microsoft.com/en-us/azure/vs-azure-tools-storage-manage-with-storage-explorer?tabs=windows)

* To attach to this storage account
* find it in Azure
* go to Access keys on the menu
* choose the Connection String of key 1 - copy it
* in Storage Explorer, choose
  - add an account
  - storage account
  - choose to connect with connection string
  - paste it in, the name will propulate
  - now you can browse the activity in the explorer

The connection string is stored in the private github repo "BmaCredentials" in the file **BackendJson/local.settings.json**
This needs to be created/copied into a release build in the BackendFunctions - more info on the [release instructions](https://github.com/hallba/BioModelAnalyzer/wiki/ReleaseProcedure#first-the-vserver)


