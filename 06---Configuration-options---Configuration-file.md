The configuration file can be modified via the UI or with a normal file editor. The settings are split down in this section to its details:

## Section: appSettings

## dataintegratorURL

the URL for the data integrator, this is usually always the same and does not need to be modified 

### FOEnvironment

The environment URL for FO, if the URL is passed through the command line this can be left blank. Make sure the URL is in format without https:// e.g. environmentxyz.axcloud.dynamics.com

### executionMode

Defines if the tool should start multiple threads or executes 1 by 1 sequential. 

### maxThreads

The maximum number of parallel threads to be used. I would not go over 10 Threads otherwise timeouts can occur. Running Initial sync will NOT run in parallel. 

### runMode

Mode to run, if not specified in the UI or the CMD it will come from the config file. Possible values:

- deployment
- deployInitialSync
- start
- stop
- pause
- export

### MFASecretKey

If you are using a user which has MFA turned on, the Secret key should be provided to generate the authentication code. 
In order to get the MFA Secret key, follow these steps:

1.	Go to your Office365 'Security info' page at: https://mysignins.microsoft.com/security-info
2.	Enter your O365 login and password
3.	Click 'Add method' and select "Authenticator app" in Combo box, click Add
4.	Click on "I want to use a different authenticator app" link
5.	Click on the 'Next' button, click on the 'Next' button
6.	Click on 'Can't scan image?'
7.	Make a note of the 'Secret key' which is displayed
8.	Open Authenticator app and click the '+' to add an account and select 'work or school account'
9.	Scan the QR code displayed on the web page
10.	When the App displays a six-digit code, click 'Next' on the web page
11.	Enter the six-digit verification code from the app into the web page and Click the 'Next' button
12.	Add your MFA Secret key from step 7 with the spaces removed to your app.config as shown below, in the same section that you add your username and password


The secret key can be also passed as an argument for the command line if e.g. run in a pipeline and the secret is stored in a Key Vault. 


## Section: ADOWIkiParamaters

### UseADOWikiUpload

Whether to use the wiki upload or not, values true/false

### AccessToken

The personal access token which needs to be generated in ADO under your account. Permissons required are only “Wiki read/write” 

### ProjectName

The projectname of the Repository

![ADOWikiRepo](https://user-images.githubusercontent.com/33001436/226865972-e7ca55e7-b358-47ab-99b5-c97c0a13e4fd.jpg)

### OrganizationURL

DevOps organization URL, e.g. https://dev.azure.com/YourOrg/

### WikiName

The Wiki name, e.g. "The-DW-WIKI.wiki" you will find this when opening the Wiki on the top

![ADOWikiName](https://user-images.githubusercontent.com/33001436/226866153-6ca45488-fe7c-4db5-870b-0609c4cb843f.jpg)

### WikiPath

The path where you want to have the root page, leave as “/” if you want to add it to the root directory. 

## Section: Solutions

The name of the solutions to be applied. The name need to come from this page:

![SolutionNames](https://user-images.githubusercontent.com/33001436/226866416-ee43130a-d9a5-4b9f-aed8-66a512f096d5.jpg)

### name

The name of the solutions as per above screenshot .

## Section: Groups

You can add multiple groups and then assign the group for specific maps. With this you can group settings, e.g. for which maps you want to run initial sync. 

### name

The name of the group, free to specify

### initialSync

values true/false. Defines if the initial sync should be ran for the maps. Be aware initial sync will be only executed in combination of runMode “deployInitialSync”. 

### targetState

defines what the target state is supposed to be after deployment. E.g. you deploy your solution / maps. A change has been detected on Customers V3 which is not running. If the target state is “Running” it will run the map, if you specify “Keep” it will remain in the status it was before the deployment.

Values: Running, Stopped, Keep 

### exceptionHandling

Defines the exception handling for initial sync. 

ignore = just continue with next map regardless of errors, skip = Skip initial sync, stop = stop process

### retry

Retry initial sync if there are self-referencing records detected, e.g. Customers with an invoice account when the customer account gets synced before the invoice account you will receive an error. 

## Section: MapConfigs

### mapName

The name of the map (Technical name) 

### version

The map version which should be applied. Actual versions can be used, e.g. 1.2.0.0 or the special value “latest” can be used then it will search for the highest version.

### authors

Publishers / authors which should be considered when selecting the highest version. If you have custom map version you probably want only the custom publisher to be picked up. 

Special value “Any” then it will pick the highest version regardless of the author. 

### keys

Integration keys separated by a comma. 

### group

The group name specified in section “groups”. 

### master

Master for the initial sync, Values: CE / FO

