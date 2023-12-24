### Run in PowerShell
`Get-Module -Name AzureRM -ListAvailable`
<img width="632" alt="image" src="https://github.com/phaledang/ai-102/assets/22444241/1c1e344e-b413-416a-9082-b81ccd7837e0">

`Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`

### Run in PowerShell as Admin

`Install-Module -Name Az -Repository PSGallery -Force`

<img width="665" alt="image" src="https://github.com/phaledang/ai-102/assets/22444241/b537356a-6c97-4b74-8fe1-806ec07085c2">

### Fix issue by -AllowClobber
`Install-Module -Name Az -Repository PSGallery -Force -AllowClobber`
<img width="662" alt="image" src="https://github.com/phaledang/ai-102/assets/22444241/773e62f1-6902-4a4b-a855-f82030077b2e">
<img width="511" alt="image" src="https://github.com/phaledang/ai-102/assets/22444241/bd3710cd-7321-42ac-bdc9-d86719410a71">

### Issue the term 'az' is not recognized
Installing the AZ modules from here(https://aka.ms/installazurecliwindows), resolved the issue "the term 'az' is not recognized as the name of a cmdlet"
### Update install
Update-Module -Name Az -Force

## References

* https://learn.microsoft.com/en-us/powershell/azure/install-azps-windows?view=azps-11.1.0&tabs=powershell&pivots=windows-psgallery