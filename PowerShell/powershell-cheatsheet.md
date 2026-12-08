# PowerShell Cheat Sheet

## Help Commands

```powershell
Get-Help
Get-Help Get-Process
Get-Command
Get-Member
```

---

## Navigation

```powershell
Get-Location
pwd

Set-Location C:\Users
cd C:\Users
GET-PSDrive

cd ..


```

---

## Listing Files and Directories

```powershell
Get-ChildItem
dir
ls

Get-ChildItem -Force
```

---

## Creating Files and Folders

```powershell
New-Item notes.txt -ItemType File

New-Item Labs -ItemType Directory
```

---

## Reading Files

```powershell
Get-Content notes.txt

type notes.txt
```

---

## Copying, Moving and Deleting

```powershell
Copy-Item notes.txt backup.txt

Move-Item notes.txt C:\Temp\

Remove-Item notes.txt

Remove-Item Labs -Recurse
```

---

## User Information

```powershell
whoami

hostname

$env:USERNAME

$env:COMPUTERNAME
```

---

## Process Management

```powershell
Get-Process

Get-Process chrome

Stop-Process -Name chrome

Stop-Process -Id 1234
```

---

## Service Management

```powershell
Get-Service

Get-Service wuauserv

Start-Service wuauserv

Stop-Service wuauserv

Restart-Service wuauserv
```

---

## Networking

### IP Configuration

```powershell
ipconfig

ipconfig /all
```

### Connectivity Testing

```powershell
ping google.com

Test-NetConnection google.com

Test-NetConnection google.com -Port 443
```

### DNS

```powershell
nslookup google.com

Resolve-DnsName google.com
```

### Network Information

```powershell
Get-NetIPAddress

Get-NetAdapter

Get-NetRoute

netstat -ano
```

---

## System Information

```powershell
Get-ComputerInfo

systeminfo

Get-Date

Get-TimeZone
```

---

## Environment Variables

```powershell
Get-ChildItem Env:

$env:PATH

$env:USERNAME

$env:COMPUTERNAME
```

---

## Event Logs

```powershell
Get-EventLog -LogName System -Newest 20

Get-WinEvent -LogName Security

Get-WinEvent -LogName Application
```

---

## Script Execution

```powershell
.\script.ps1

PowerShell -ExecutionPolicy Bypass -File script.ps1
```

---

## Command History and Shortcuts

```powershell
history

cls
```

### Keyboard Shortcuts

- Tab → Auto-complete commands and paths
- Ctrl + C → Stop the current command
- Ctrl + R → Search command history

---

## Useful Commands for IT Support and Cybersecurity

```powershell
Get-LocalUser

Get-LocalGroup

Get-LocalGroupMember Administrators

Get-NetTCPConnection

Get-NetFirewallProfile

Get-Net
