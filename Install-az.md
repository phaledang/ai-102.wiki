Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile .\AzureCLI.msi; Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'; rm .\AzureCLI.msi


Get-Module -Name AzureRM -ListAvailable
<img width="632" alt="image" src="https://github.com/phaledang/ai-102/assets/22444241/1c1e344e-b413-416a-9082-b81ccd7837e0">

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

### Run in PowerShell as Admin

Install-Module -Name Az -Repository PSGallery -Force
* References
https://learn.microsoft.com/en-us/powershell/azure/install-azps-windows?view=azps-11.1.0&tabs=powershell&pivots=windows-psgallery