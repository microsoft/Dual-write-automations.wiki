# Overview

This sections describes what functionalities the tool can cover, e.g.
-	Apply the latest map version based on authors or any author
-	Apply integration keys
-	Refresh tables
-	Stop/Start the maps before and after
-	Run's on multi-threading, means multiple maps are applied at the same time.
-	Uploads maps to ADO Wiki 
-	Start / Stop / Pause maps 
-	Export configurations in the correct order 
-	Run initial sync 
-	Parallel deployment to multiple target environments only using command line or multiple instances of the UI
Generally the tool has a UI and a Console application execution. Ultimately the UI will call the console application with arguments. 
This makes it possible to also run any of what you are running in the UI also in an Azure pipeline. 
Be aware every function runs based on the configuration file, e.g. stopping maps will only stop the maps which are specified in the config. 

## Apply solutions

The tool will apply the Dual-Write solutions specified in the configuration automatically at start if the flag is enabled. 

## Deployment 

You can deploy your map changes, means the tool can detect if there is a higher version of the map in the target environment based on the configuration.

E.g. You develop a higher map version on Customers V3 as version 3.0.0.1.  You export the solution from the DEV instance into the higher instance where version 3.0.0.0 is present.

When running the tool and you select “deployment” as run mode it will apply the solution and detects that the Customers V3 map has a higher version available. It will Stop the map, apply the new version, refresh the tables, apply integration keys (if they are different) and then start the map again.

If there are any errors in this process, it will revert to the previous map version.  

## Initial Sync 

Similar to the deployment you can also run an initial sync with the tool based on the configuration you specify. 

Whenever “Deploy initial sync” is specified to run, the tool will first run the same steps as in “Deployment” and then run maps sequentially with Initial sync. 

In the configuration file you can split the maps into groups which is explained further down. This enables you to run initial Sync just for a specific set of maps. 

Also if the “retry” option is set in the configuration, it will detect based on the error if the error is caused by self-referencing records and will retry the initial sync, e.g. Customers with invoice account. 

For error handling you can specify if the tool should stop when errors occurs, continue or should it  simply “Skip initial Sync” if it fails which puts the map in running state after that. 

![GroupsSetting](https://user-images.githubusercontent.com/33001436/226857517-05e0a73f-eff7-4774-b18e-21370563328a.jpg)


## Exporting configurations

Exporting configuration will export the maps of the target environment and create a new config file in the local directory with the result. 

You can specify in which status you want to export the maps. E.g. if you do the first initial export from a “Master” environment you want to only export the maps in “Running” state because these are the maps you really use.

The export operation will export the following: 
-	Maps in specified status 
-	Integration keys 
-	Authors / Publishers of the map
-	Solutions available


During the export it will get the default dependencies and it tries to put the maps in the correct order.

After the export you would want to “clean-up” the generated configuration file for your need. The config file can be re-used across multiple environments with the same setup, e.g., from dev environment to unit test, UAT and Prod. 

## ADO Wiki upload 

This functionality is meant to cover documentation for your project & custom maps. Not everyone has access to see the mapping and the history of the maps due to permissions. 

The ADO Wiki upload will take a snapshot of the specified environment and upload it to an ADO Wiki.

It will create an overview page of all the maps in your configuration and for each map it generates a subpage. Each map page also has a history of a versions. On the main map page, you can use the standard ADO revisions to compare each version and what changed.

In ADO this looks like that: 


![ADOWiki001](https://user-images.githubusercontent.com/33001436/226858022-8ccf5f48-f8cc-4aaa-a30f-29375b747d13.jpg)

And the map overview:

![ADOWiki002](https://user-images.githubusercontent.com/33001436/226858038-e3aadaa8-5475-44de-b5aa-0d9f0cdfa56b.jpg)

## Start / Stop /Pause Maps

Using the “Start/Stop/Pause” mode it will do the action you select based on the configuration.

If the maps are in a paused state, you need to select “Start” action to resume them. 


