# Method

# Basic Checks

## Network 

```powershell
ipconfig /all
route print
netstat -ano
```

## Applications

```powershell
# 32 Bit
Get-ItemProperty "HKLM:\SOFTWARE\Wow6432Node\Microsoft\Windows\CurrentVersion\Uninstall\*" | select displayname

# 64 Bit
Get-ItemProperty "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\*" | select displayname
``` 

- Additionally check files and programs under `C:\` 


## Processes 

```powershell
Get-Process
```

# File Search

```powershell
Get-ChildItem -Path C:\ -Include *.ini,*.yml,*.cfg -Recursive -ErrorAction SilentlyContinue

```



