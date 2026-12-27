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
## Working with Drives

Use the following command to view available volumes and drive letters:

```powershell
Get-Volume
```

Example output:

```text
DriveLetter FileSystemLabel
----------- ---------------
C           Windows
E           T7 Shield
```

To access a drive, use its drive letter rather than its volume label.

For example, if the volume label is **T7 Shield** and the drive letter is **E**, switch to the drive using:

```powershell
E:
```

To view the contents of the drive:

```powershell
dir
```

Notes:

- PowerShell uses drive letters (C:, D:, E:) for navigation.
- The volume label (e.g. T7 Shield) is a friendly name and cannot be used directly to navigate to the drive.
- Use `Get-Volume` or `Get-PSDrive` to identify the correct drive letter.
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
## Writing to Files

```powershell
Set-Content notes.txt -Value "Hello"
Add-Content notes.txt -Value "Another line"
```

* `Set-Content` writes text to a file and creates it if needed. **It replaces what's already there.**
* `Add-Content` adds to the end and keeps the existing text.
* `-Value` is the text to write.

## Opening and Paging Files

```powershell
notepad notes.txt
Get-Content notes.txt | more
```

* `notepad` opens the file in Notepad.
* `more` shows one page at a time (Space = next page, Q = quit).

## File Details and the Pipe

```powershell
Get-Item notes.txt
Get-Item notes.txt | Select-Object Name, Length
```

* `Get-Item` gets information about a file, not the text inside it.
* `|` (pipe) passes the result of one command to the next.
* `Select-Object` shows only the properties you choose.
* `Length` is the file size in bytes.

## Alternate Data Streams (ADS)

```powershell
Set-Content notes.txt -Stream secret -Value "Hidden text"
Get-Item notes.txt -Stream *
Get-Content notes.txt -Stream secret
Remove-Item notes.txt -Stream secret
```

* `-Stream` works on a named stream instead of the normal content.
* `*` means "all", so `-Stream *` lists every stream.
* **Without `-Stream`, `Remove-Item` deletes the whole file.**

```powershell
Get-Content file.pdf -Stream Zone.Identifier
Unblock-File file.pdf
```

* `Zone.Identifier` shows where a downloaded file came from (`ZoneId=3` = internet).
* `Unblock-File` removes that mark. Only use it on files you trust.

See also: [NTFS notes](../windows/ntfs.md) | [ADS practical](../cybersecurity/practical/ads-demo.md)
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
