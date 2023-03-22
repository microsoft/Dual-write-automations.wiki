# Using the UI

![UIOverview](https://user-images.githubusercontent.com/33001436/226858968-4920e260-944b-4d8b-ac7a-40871a0a74c0.jpg)


### 1. Authentication

You can specify the username / password for the environment where the user has access to the backend Dual-write page.

This data will be entered during start into the edge browser window what opens to retrieve the token. If you do not store the password or username, the tool still works but you need to enter the data manually once the browser opens. 

Also,  once you are logged in, it will store the token in the local execution folder if you decide to execute multiple times it can re-use the token and it saves opening edge again. 

The token can be used maximum of 24 hours. 

### 2. Environments

Here you specify the FO environment URL on which you want to execute the tool. You can add the environment to the list in step 3. 
At the bottom where it says: “Direct dual-write page” you can open the backend page directly for this environment. 

### 3. Environment list

You can add environments to the list, by double clicking on one of the environments in the list it will be added to the “FO Environment URL”. 
This way you can switch easily between environments.

### 4. Apply Solutions

Choose whether you want to apply the solutions from the config file or not. 

### 5. ADO Wiki upload 

Overwrites the parameter in the configuration file and triggers the ADO Wiki upload. Make sure the parameters (where can they be set) are all set for the wiki upload

### 6. Run mode

Specify which action you want to execute. This runs solely on only the maps in the configuration file. E.g. if you say “Start maps” or “Pause maps” it will only execute it for the ones in the configuration. 

**Default from configuration:**

Takes the runMode of the selected config file

**Deploy Maps:**

Deploys the maps based on section “Deployment”

**Deploy and initial sync where set in config:**

Deploys maps and runs Initial Sync based on section Initial Sync 

**Start maps:**

Starts all the maps in the configuration file. If the maps are paused, it will resume them. 

**Stop maps:**

Stops all the maps in the configuration file.

**Pause maps:**

Pauses all the maps in the configuration file.

**Export configuration:**

Exports the maps from the target environment and creates a new config file. After the process is complete you will find a new config file in the dropdown. 

### 7. Log Level

Specify the detail level for logs. If DEBUG is enabled, it can generate big log files as it saves the HTTP calls and responses. 
No access tokens are stored in the log files. 

Error will only log any errors encountered during the process execution.

Information will log the current stage in the process, which map is being enabled etc. 

### 8. Config file 

The configuration file that will be used for the current execution. Lists all available config files of the current directory. 

### 9. Edit config

Opens the visual configuration editor. The config can be also edited in a notepad.

![EditConfig](https://user-images.githubusercontent.com/33001436/226863993-fe101f2e-2322-4d6d-a130-aa7a3a430045.jpg)

 
### 10. Start

Runs the tool (executes the command-line tool and redirects outputs to the log console) 

### 11. Stop

Forcibly kills the execution of the process 
