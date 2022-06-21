<sub>[Home](./)</sub>

# Registry - Legal Notice
Registry values which control the legal notice - a screen appearing when attempting to login to a device typically containing legal notices the user must agree to by clicking OK prior to logging in.

- Path: `HKLM > Software > Microsoft > Windows > CurrentVersion > Policies > System
- Item: legalnoticecaption - text of the caption/header
- Item: legalnoticetext - body of text for the notice

PowerShell script to set these values:

```
$registryPath = "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System"
Set-ItemProperty -Path $registryPath -Name "legalnoticecaption" -Value ""
Set-ItemProperty -Path $registryPath -Name "legalnoticetext" -Value ""
```