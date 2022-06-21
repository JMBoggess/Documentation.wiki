<sub>[Home](./)</sub>

## Autologin
- HKey_Local_Machine\Software\Microsoft\Windows NT\CurrentVersion\Winlogon
  - **DefaultUserName**: User name/email address
  - **DefaultPassword**: PASSWORD
  - **DefaultDomainName**: Company domain
  - Unsure of purpose: **AutoAdminLogon**: 1
  - All are "Reg_SZ" type

PowerShell Script for Setting user and password:
```
$registryPath = "HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion\WinLogon"
Set-ItemProperty -Path $registryPath -Name "DefaultUserName" -Value "user"
Set-ItemProperty -Path $registryPath -Name "DefaultPassword" -Value "pass"
```