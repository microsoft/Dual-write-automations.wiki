To run it in an Azure pipeline, make sure the host has MS Edge installed. 
1.	Check in the executables into a repo
2.	Create a pipeline, check out the code and run against the DWHelperCMD.exe

Example YAML:

``` 
jobs:
- job: Job_1
  displayName: Agent job 1
  pool:
    vmImage: windows-latest
  steps:
  - checkout: self
    fetchDepth: 1
  - task: AzureKeyVault@2
    displayName: 'Azure Key Vault: DWAutoDeployment'
    inputs:
      ConnectedServiceName: <ServiceConnection>
      KeyVaultName: DWAutoDeployment
      RunAsPreJob: true
  - task: CopyFiles@2
    displayName: 'Copy Files to: $(Build.ArtifactStagingDirectory)'
    inputs:
      SourceFolder: $(Build.Repository.LocalPath)
      TargetFolder: $(Build.ArtifactStagingDirectory)
  - task: UseDotNet@2
    displayName: Use .NET Core sdk 6.0.x
    inputs:
      version: 6.0.x
  - task: CmdLine@2
    displayName: Command Line Script
    inputs:
      script: ' $(Build.ArtifactStagingDirectory)/DWHelper.exe -u "$(username)" -p "$(password)" -e "environment.cloudax.dynamics.com"'
...


```