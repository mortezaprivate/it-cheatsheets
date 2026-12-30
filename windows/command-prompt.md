# Windows Command Prompt (CMD) Reference

An A–Z reference of Windows command-line commands, each with a plain-English explanation and examples you can copy.

- Get built-in help for almost any command with `command /?`, for example `robocopy /?`.
- Commands are **not** case-sensitive. `DIR` and `dir` are the same.
- Names such as `C:\Temp`, `PC01`, `Server01` and `contoso.com` are placeholders. Replace them with your own.

## Contents

- [Labels used in this guide](#labels-used-in-this-guide)
- [CMD basics](#cmd-basics)
- [Find a command by task](#find-a-command-by-task)
- [A–Z commands](#az-commands)
- [Windows Server and Active Directory tools](#windows-server-and-active-directory-tools)
- [Sysinternals and other downloads](#sysinternals-and-other-downloads)
- [Retired and legacy commands](#retired-and-legacy-commands)
- [Further reading](#further-reading)

### Command index

**[A](#a)** – [ANSI](#ansi) · [ARP](#arp) · [ASSOC](#assoc) · [ATTRIB](#attrib) · [AUDITPOL](#auditpol)

**[B](#b)** – [BCDBOOT](#bcdboot) · [BCDEDIT](#bcdedit) · [BITSADMIN](#bitsadmin)

**[C](#c)** – [CALL](#call) · [CD / CHDIR](#cd--chdir) · [CERTREQ](#certreq) · [CERTUTIL](#certutil) · [CHANGE](#change) · [CHCP](#chcp) · [CHKDSK](#chkdsk) · [CHKNTFS](#chkntfs) · [CHOICE](#choice) · [CIPHER](#cipher) · [CLEANMGR](#cleanmgr) · [CLIP](#clip) · [CLS](#cls) · [CMD](#cmd) · [CMDKEY](#cmdkey) · [COLOR](#color) · [COMP](#comp) · [COMPACT](#compact) · [CONVERT](#convert) · [COPY](#copy) · [CSCRIPT](#cscript) · [CURL](#curl)

**[D](#d)** – [DATE](#date) · [DEFRAG](#defrag) · [DEL / ERASE](#del--erase) · [DIR](#dir) · [DISKPART](#diskpart) · [DISM](#dism) · [DOSKEY](#doskey) · [DRIVERQUERY](#driverquery)

**[E](#e)** – [ECHO](#echo) · [ENDLOCAL](#endlocal) · [EVENTCREATE](#eventcreate) · [EXIT](#exit) · [EXPAND](#expand) · [EXPLORER](#explorer)

**[F](#f)** – [FC](#fc) · [FIND](#find) · [FINDSTR](#findstr) · [FLTMC](#fltmc) · [FONDUE](#fondue) · [FOR](#for) · [FOR /F](#for-f) · [FORFILES](#forfiles) · [FORMAT](#format) · [FSUTIL](#fsutil) · [FTP](#ftp) · [FTYPE](#ftype)

**[G](#g)** – [GETMAC](#getmac) · [GOTO](#goto) · [GPRESULT](#gpresult) · [GPUPDATE](#gpupdate)

**[H](#h)** – [HELP](#help) · [HOSTNAME](#hostname)

**[I](#i)** – [ICACLS](#icacls) · [IEXPRESS](#iexpress) · [IF](#if) · [IPCONFIG](#ipconfig)

**[K](#k)** – [KLIST](#klist)

**[L](#l)** – [LABEL](#label) · [LODCTR](#lodctr) · [LOGMAN](#logman) · [LOGOFF](#logoff)

**[M](#m)** – [MAKECAB](#makecab) · [MANAGE-BDE](#manage-bde) · [MD / MKDIR](#md--mkdir) · [MKLINK](#mklink) · [MODE](#mode) · [MORE](#more) · [MOUNTVOL](#mountvol) · [MOVE](#move) · [MSG](#msg) · [MSIEXEC](#msiexec) · [MSINFO32](#msinfo32) · [MSTSC](#mstsc)

**[N](#n)** – [NBTSTAT](#nbtstat) · [NET](#net) · [NETSH](#netsh) · [NETSTAT](#netstat) · [NSLOOKUP](#nslookup)

**[O](#o)** – [OPENFILES](#openfiles)

**[P](#p)** – [PATH](#path) · [PATHPING](#pathping) · [PAUSE](#pause) · [PERFMON](#perfmon) · [PING](#ping) · [PKTMON](#pktmon) · [PNPUTIL](#pnputil) · [POPD](#popd) · [POWERCFG](#powercfg) · [POWERSHELL](#powershell) · [PRINT](#print) · [PRINTBRM](#printbrm) · [PRNMNGR and related scripts](#prnmngr-and-related-scripts) · [PROMPT](#prompt) · [PUSHD](#pushd)

**[Q](#q)** – [QUERY](#query)

**[R](#r)** – [RASDIAL](#rasdial) · [RASPHONE](#rasphone) · [RD / RMDIR](#rd--rmdir) · [REAGENTC](#reagentc) · [RECOVER](#recover) · [REG](#reg) · [REGEDIT](#regedit) · [REGINI](#regini) · [REGSVR32](#regsvr32) · [RELOG](#relog) · [REM and ::](#rem-and-) · [REN / RENAME](#ren--rename) · [REPLACE](#replace) · [RESET SESSION](#reset-session) · [ROBOCOPY](#robocopy) · [ROUTE](#route) · [RUNAS](#runas) · [RUNDLL32](#rundll32)

**[S](#s)** – [SC](#sc) · [SCHTASKS](#schtasks) · [SECEDIT](#secedit) · [SET](#set) · [SETLOCAL](#setlocal) · [SETX](#setx) · [SFC](#sfc) · [SHIFT](#shift) · [SHUTDOWN](#shutdown) · [SLMGR](#slmgr) · [SORT](#sort) · [SSH](#ssh) · [START](#start) · [SUBST](#subst) · [SUDO](#sudo) · [SYSTEMINFO](#systeminfo)

**[T](#t)** – [TAKEOWN](#takeown) · [TAR](#tar) · [TASKKILL](#taskkill) · [TASKLIST](#tasklist) · [TELNET](#telnet) · [TIME](#time) · [TIMEOUT](#timeout) · [TITLE](#title) · [TRACERT](#tracert) · [TREE](#tree) · [TSCON](#tscon) · [TSDISCON](#tsdiscon) · [TSKILL](#tskill) · [TYPE](#type) · [TYPEPERF](#typeperf) · [TZUTIL](#tzutil)

**[V](#v)** – [VER](#ver) · [VERIFIER](#verifier) · [VERIFY](#verify) · [VOL](#vol) · [VSSADMIN](#vssadmin)

**[W](#w)** – [W32TM](#w32tm) · [WAITFOR](#waitfor) · [WBADMIN](#wbadmin) · [WECUTIL](#wecutil) · [WEVTUTIL](#wevtutil) · [WHERE](#where) · [WHOAMI](#whoami) · [WINGET](#winget) · [WINRM](#winrm) · [WINRS](#winrs) · [WINSAT](#winsat) · [WMIC](#wmic) · [WPR](#wpr) · [WSCRIPT](#wscript) · [WSL](#wsl)

**[X](#x)** – [XCOPY](#xcopy)

## Labels used in this guide

| Label | Meaning |
|---|---|
| **Internal** | Built into `cmd.exe` itself. From PowerShell, run it with `cmd /c`, e.g. `cmd /c ver`. |
| **External** | A separate program or script supplied with Windows. |
| **Admin** | Some or all uses need an elevated prompt (right-click > *Run as administrator*). |
| **Optional** | Needs a Windows feature, a particular edition or a separate install. |
| **Legacy** | Still found on some systems, but has a better replacement. |
| ⚠️ | Can delete data, stop Windows from starting or cut off access. Read the notes first. |

## CMD basics

### Operators and redirection

| Symbol | What it does | Example |
|---|---|---|
| `>` | Send output to a file, replacing its contents | `dir > files.txt` |
| `>>` | Append output to a file | `echo Done >> log.txt` |
| `<` | Read input from a file | `sort < names.txt` |
| `2>` | Redirect error messages | `del old.txt 2> errors.txt` |
| `2>&1` | Send errors to the same place as output | `ping PC01 > log.txt 2>&1` |
| `> nul` | Discard output | `timeout /t 5 > nul` |
| `\|` | Pass output to another command | `tasklist \| find "chrome"` |
| `&` | Run one command, then the next | `cd C:\Temp & dir` |
| `&&` | Run the next only if the first succeeds | `md Backup && cd Backup` |
| `\|\|` | Run the next only if the first fails | `ping -n 1 PC01 \|\| echo Offline` |
| `( )` | Group commands | `(echo One & echo Two) > out.txt` |
| `^` | Escape a special character, or continue a line | `echo Fish ^& chips` |
| `" "` | Wrap paths that contain spaces | `cd "C:\Program Files"` |
| `*` and `?` | Match any characters, or a single character | `dir *.txt` |

### Useful built-in variables

| Variable | Contains |
|---|---|
| `%USERNAME%` | Signed-in user name |
| `%USERPROFILE%` | Your profile folder, e.g. `C:\Users\Sam` |
| `%COMPUTERNAME%` | Computer name |
| `%CD%` | Current folder |
| `%DATE%` / `%TIME%` | Current date / time, in your regional format |
| `%TEMP%` | Temporary files folder |
| `%WINDIR%` | Windows folder |
| `%PATH%` | Folders searched for programs |
| `%ERRORLEVEL%` | Exit code of the last command (`0` usually means success) |
| `%RANDOM%` | Random number from 0 to 32767 |
| `%~dp0` | Folder containing the running batch file (batch files only) |

### Command line or batch file?

`FOR` variables use **one** percent sign at the prompt and **two** in a `.bat` or `.cmd` file:

```bat
:: Typed at the prompt
for %f in (*.txt) do echo %f

:: Inside a batch file
for %%f in (*.txt) do echo %%f
```

Unless noted, examples below work at the prompt. Examples containing `%%`, labels or several lines of logic are for batch files.

## Find a command by task

| I want to... | Use |
|---|---|
| Move around and list folders | `CD`, `DIR`, `TREE`, `PUSHD`, `POPD` |
| Copy or back up files | `COPY`, `XCOPY`, `ROBOCOPY`, `TAR`, `WBADMIN` |
| Delete or rename files | `DEL`, `RD`, `REN`, `MOVE` |
| Search file contents | `FIND`, `FINDSTR` |
| Find a file or program | `DIR /S`, `WHERE`, `FORFILES` |
| Compare files | `FC`, `COMP` |
| Change file permissions | `ICACLS`, `TAKEOWN`, `ATTRIB` |
| Troubleshoot a network | `IPCONFIG`, `PING`, `TRACERT`, `PATHPING`, `NSLOOKUP`, `NETSTAT` |
| See or stop running programs | `TASKLIST`, `TASKKILL` |
| Manage services | `SC`, `NET START`, `NET STOP` |
| Schedule a job | `SCHTASKS` |
| Repair Windows | `DISM`, `SFC`, `CHKDSK` |
| Get system details | `SYSTEMINFO`, `VER`, `HOSTNAME`, `DRIVERQUERY` |
| Manage users and shares | `NET USER`, `NET LOCALGROUP`, `NET SHARE`, `NET USE` |
| Install software | `WINGET`, `MSIEXEC` |
| Shut down or restart | `SHUTDOWN` |

## A–Z commands

## A

### ANSI
**Feature, not a command.** Windows 10 and later consoles understand ANSI escape codes for coloured text. `31` is red, `32` green, `33` yellow and `0` resets.

```bat
@echo off
for /f %%a in ('echo prompt $E ^| cmd') do set "ESC=%%a"
echo %ESC%[32mSuccess%ESC%[0m and %ESC%[31mError%ESC%[0m
```

### ARP
**External · Admin to change entries.** Shows or edits the table that maps IP addresses to hardware (MAC) addresses.

```bat
:: Show the table
arp -a

:: Remove one entry
arp -d 192.168.1.50
```

### ASSOC
**Internal · Admin to change.** Shows or changes the file type linked to an extension. Works with [FTYPE](#ftype). The app chosen in Windows Settings normally takes priority.

```bat
assoc .txt
assoc .log=txtfile
```

### ATTRIB
**External.** Shows or changes file attributes: `R` read-only, `H` hidden, `S` system, `A` archive. Use `+` to set and `-` to clear.

```bat
attrib report.docx
attrib +r report.docx

:: Unhide everything in a folder and its subfolders
attrib -h -s "D:\Photos\*" /s /d
```

### AUDITPOL
**External · Admin.** Shows or changes the security audit policy, which decides what is written to the Security log.

```bat
auditpol /get /category:*
auditpol /set /subcategory:"Logon" /success:enable /failure:enable
```

## B

### BCDBOOT
**External · Admin.** ⚠️ Creates or repairs boot files on the system partition. Usually run from recovery media, where drive letters may differ.

```bat
:: Rebuild UEFI boot files; S: is the EFI system partition
bcdboot C:\Windows /s S: /f UEFI
```

### BCDEDIT
**External · Admin.** ⚠️ Views or edits boot configuration. Export a backup before making any change.

```bat
bcdedit /enum
bcdedit /export C:\Temp\bcd-backup

:: Wait 10 seconds at the boot menu
bcdedit /timeout 10
```

### BITSADMIN
**External · Legacy.** Manages background file transfers. Microsoft recommends the PowerShell BITS cmdlets instead; [CURL](#curl) is simpler for one-off downloads.

```bat
bitsadmin /list
bitsadmin /transfer MyJob /download /priority normal https://example.com/file.zip C:\Temp\file.zip
```

## C

### CALL
**Internal.** Runs another batch file, or a labelled section of the current one, and then returns. Without `CALL`, control never comes back from the second batch file.

```bat
@echo off
call other.bat
call :greet Sam
exit /b

:greet
echo Hello %1
exit /b
```

### CD / CHDIR
**Internal.** Shows or changes the current folder. Add `/d` to change drive as well.

```bat
cd
cd ..
cd /d D:\Projects
```

### CERTREQ
**External.** Creates certificate requests and submits them to a certification authority.

```bat
certreq -new request.inf request.req
certreq -accept certificate.cer
```

### CERTUTIL
**External.** Certificate management tool that also calculates file hashes and converts Base64.

```bat
:: Check a download against its published hash
certutil -hashfile setup.exe SHA256

:: List your personal certificates
certutil -user -store My

certutil -encode input.bin output.txt
certutil -decode output.txt original.bin
```

### CHANGE
**External · Optional.** Remote Desktop Session Host settings: allow or block logons, map ports, or switch to install mode.

```bat
change logon /query
change user /install
change user /execute
```

### CHCP
**External.** Shows or sets the console code page (character set). `65001` is UTF-8.

```bat
chcp
chcp 65001
```

### CHKDSK
**External · Admin.** Checks a disk for errors. Without options it only reports. Repairs to the Windows drive are scheduled for the next restart.

```bat
chkdsk C:

:: Fix file system errors
chkdsk D: /f

:: Also look for bad sectors (can take hours)
chkdsk D: /r
```

### CHKNTFS
**External · Admin.** Shows or changes whether a drive is checked at startup.

```bat
chkntfs C:

:: Exclude D: from the startup check
chkntfs /x D:
```

### CHOICE
**External.** Asks the user to press one of a set of keys. The position of the chosen key is returned in `ERRORLEVEL`. Test the highest number first.

```bat
@echo off
choice /c YN /m "Continue?" /t 10 /d N
if errorlevel 2 goto :no
echo You chose Yes
exit /b
:no
echo You chose No
```

### CIPHER
**External.** ⚠️ Shows or changes NTFS encryption (EFS). Back up your encryption key, because without it the files cannot be read. `/w` overwrites free space only and leaves existing files alone.

```bat
cipher
cipher /e C:\Private

:: Back up your encryption certificate and key
cipher /x C:\Temp\efs-backup

:: Overwrite free space on D: so deleted files are harder to recover
cipher /w:D:\
```

### CLEANMGR
**External.** Opens Disk Cleanup. `/sageset` saves a set of choices and `/sagerun` replays it.

```bat
cleanmgr /d C:
cleanmgr /sageset:1
cleanmgr /sagerun:1
```

### CLIP
**External.** Copies command output or a file to the clipboard.

```bat
ipconfig | clip
clip < notes.txt
```

### CLS
**Internal.** Clears the screen.

```bat
cls
```

### CMD
**External.** Starts a new command interpreter. `/c` runs a command and closes; `/k` runs it and stays open.

```bat
cmd /c dir C:\
cmd /k "cd /d C:\Projects"
```

### CMDKEY
**External.** Lists, adds and deletes saved user names and passwords. Use `/pass` with no value to be prompted, so the password does not appear on screen.

```bat
cmdkey /list
cmdkey /add:Server01 /user:CONTOSO\sam /pass
cmdkey /delete:Server01
```

### COLOR
**Internal.** Sets console colours using two hex digits: background, then text. With no value it restores the defaults.

```bat
:: Black background, light green text
color 0A
color
```

### COMP
**External.** Compares two files byte by byte. For text files, [FC](#fc) is usually easier to read.

```bat
comp file1.bin file2.bin /m
```

### COMPACT
**External.** Shows or changes NTFS compression.

```bat
compact C:\Logs

:: Compress a folder and its subfolders
compact /c /s:C:\Logs

:: Check whether Windows itself is compressed
compact /compactos:query
```

### CONVERT
**External · Admin.** Converts a FAT or FAT32 volume to NTFS while keeping its files. This is one-way, so back up first.

```bat
convert E: /fs:ntfs
```

### COPY
**Internal.** Copies files. It does not copy subfolders; use [ROBOCOPY](#robocopy) for that. `/y` overwrites without asking.

```bat
copy report.docx D:\Backup\
copy /y *.txt D:\Backup\

:: Join text files
copy part1.txt+part2.txt combined.txt
```

### CSCRIPT
**External · Legacy.** Runs VBScript or JScript files with output in the console. VBScript is deprecated, so prefer PowerShell for new scripts.

```bat
cscript //nologo script.vbs
```

### CURL
**External.** Transfers data to or from URLs. Included with Windows 10 version 1803 and later.

```bat
:: Download, following redirects
curl -L -o file.zip https://example.com/file.zip

:: Show response headers only
curl -I https://example.com

:: Send JSON
curl -X POST -H "Content-Type: application/json" -d "{\"name\":\"Sam\"}" https://example.com/api
```

## D

### DATE
**Internal · Admin to change.** Shows or sets the date. `/t` shows it without asking for a new one.

```bat
date /t
```

### DEFRAG
**External · Admin.** Analyses and optimises drives. `/o` picks the right method for the drive type, such as TRIM for SSDs.

```bat
defrag C: /a
defrag C: /o
```

### DEL / ERASE
**Internal.** ⚠️ Deletes files permanently, bypassing the Recycle Bin. Run `DIR` with the same pattern first to see what will match.

```bat
del old.txt

:: Ask before each deletion
del /p *.tmp

:: Delete .tmp files in this folder and all subfolders, without prompting
del /s /q *.tmp
```

### DIR
**Internal.** Lists files and folders.

```bat
dir

:: Include hidden files
dir /a

:: Bare full paths of every PDF below this folder
dir /s /b *.pdf

:: Newest first, then largest first
dir /o-d
dir /o-s
```

### DISKPART
**External · Admin.** ⚠️ Manages disks, partitions and volumes. `clean` wipes the selected disk's partition information **immediately and without confirmation**, so always check `list disk` and `detail disk` first.

```bat
diskpart
```

These are typed at the `DISKPART>` prompt:

| Command | Purpose |
|---|---|
| `list disk` / `list volume` | Show disks or volumes |
| `select disk 1` | Choose what later commands act on |
| `detail disk` | Show details, to confirm the selection |
| `clean` | ⚠️ Remove all partitions from the selected disk |
| `convert gpt` | Change an empty disk to GPT |
| `create partition primary` | Create a partition |
| `format fs=ntfs label="Data" quick` | ⚠️ Format the selected volume |
| `assign letter=E` | Give the volume a drive letter |
| `extend` / `shrink desired=10240` | Grow, or shrink by 10,240 MB |
| `attributes disk clear readonly` | Remove read-only status |
| `rescan` | Look for new disks |
| `exit` | Leave DiskPart |

### DISM
**External · Admin.** Services Windows images: repairs the component store, manages optional features and works with `.wim` files.

```bat
:: Check, then repair, the running copy of Windows
dism /online /cleanup-image /scanhealth
dism /online /cleanup-image /restorehealth

:: List features, then enable one
dism /online /get-features /format:table
dism /online /enable-feature /featurename:TelnetClient
```

### DOSKEY
**External.** Recalls command history and creates command shortcuts (macros). Macros last until the window closes.

```bat
doskey /history
doskey ll=dir /a $*
doskey /macros
```

### DRIVERQUERY
**External.** Lists installed device drivers.

```bat
driverquery
driverquery /v /fo csv > drivers.csv
driverquery /si
```

## E

### ECHO
**Internal.** Displays text, or turns command echoing on or off. `echo.` prints a blank line.

```bat
@echo off
echo Hello, %USERNAME%
echo.
echo Saved to a file > output.txt
```

### ENDLOCAL
**Internal.** Ends the variable changes started by [SETLOCAL](#setlocal). Put `ENDLOCAL` and `SET` on one line to pass a value out.

```bat
@echo off
setlocal
set "result=42"
endlocal & set "result=%result%"
echo %result%
```

### EVENTCREATE
**External · Admin.** Writes a custom entry to an event log. IDs must be from 1 to 1000.

```bat
eventcreate /t INFORMATION /id 100 /l APPLICATION /so BackupScript /d "Backup finished"
```

### EXIT
**Internal.** Closes the command prompt. In a batch file, `exit /b` leaves only the script and can return an exit code.

```bat
exit
exit /b 1
```

### EXPAND
**External.** Extracts files from cabinet (`.cab`) archives. For `.zip` files use [TAR](#tar).

```bat
:: List, then extract
expand -d drivers.cab
expand drivers.cab -F:* C:\Temp\Drivers
```

### EXPLORER
**External.** Opens File Explorer.

```bat
explorer .
explorer /select,"C:\Temp\report.docx"
```

## F

### FC
**External.** Compares two files and shows the differences.

```bat
:: Text comparison with line numbers
fc /n old.txt new.txt

:: Binary comparison
fc /b file1.exe file2.exe
```

### FIND
**External.** Searches for exact text. `/i` ignores case, `/n` shows line numbers, `/c` counts matching lines and `/v` shows non-matching lines.

```bat
find /i "error" app.log
tasklist | find /i "chrome"

:: Count the files in a folder
dir /b /a-d | find /c /v ""
```

### FINDSTR
**External.** A more powerful text search with several terms, subfolders and basic regular expressions. Separate words are treated as alternatives unless you use `/c:`.

```bat
:: Lines with "error" OR "warning"
findstr /i "error warning" app.log

:: An exact phrase
findstr /i /c:"access denied" app.log

:: Search all .txt files below this folder, with line numbers
findstr /s /i /n "invoice" *.txt

:: Regular expression: lines starting with a digit
findstr /r "^[0-9]" data.txt
```

### FLTMC
**External · Admin.** Lists and manages file system filter drivers, such as those used by antivirus and backup software.

```bat
fltmc filters
fltmc instances
```

### FONDUE
**External · Admin.** Adds optional Windows features, downloading them if needed.

```bat
fondue /enable-feature:NetFx3
```

### FOR
**Internal.** Repeats a command for each item. Use `%%` instead of `%` in batch files.

```bat
:: Each matching file
for %f in (*.txt) do echo %f

:: Including subfolders
for /r C:\Logs %f in (*.log) do echo %f

:: Each folder
for /d %d in (*) do echo %d

:: Count 1 to 5 (start, step, end)
for /l %i in (1,1,5) do echo %i
```

Add modifiers to split a path: `%~nf` name, `%~xf` extension, `%~dpf` drive and folder, `%~zf` size.

### FOR /F
**Internal.** Loops through the lines of a file or the output of a command. `tokens` picks columns and `delims` sets the separator.

```bat
:: Read a file line by line
for /f "usebackq delims=" %a in ("my list.txt") do echo %a

:: Columns 1 and 3 of a CSV, skipping the header
for /f "skip=1 tokens=1,3 delims=," %a in (data.csv) do echo %a - %b

:: Store command output in a variable
for /f "delims=" %a in ('hostname') do set "PCNAME=%a"
```

### FORFILES
**External.** Selects files by date and runs a command on each. ⚠️ Test with `echo` before switching to `del`.

```bat
:: Show logs last modified 30 or more days ago
forfiles /p C:\Logs /s /m *.log /d -30 /c "cmd /c echo @path"

:: Delete them
forfiles /p C:\Logs /s /m *.log /d -30 /c "cmd /c del @path"
```

### FORMAT
**External · Admin.** ⚠️ Erases a drive and prepares it for use. Check the drive letter carefully.

```bat
format E: /fs:NTFS /v:Data /q
format F: /fs:exFAT /q
```

### FSUTIL
**External · Admin for most uses.** Advanced file system tasks.

```bat
fsutil volume diskfree C:
fsutil fsinfo drives

:: Create a 1 MB test file
fsutil file createnew test.bin 1048576

:: Check whether a volume is flagged for checking
fsutil dirty query C:
```

### FTP
**External.** Transfers files with an FTP server. FTP is unencrypted, so use `sftp` or `scp` for anything private. Common commands inside it are `ls`, `get`, `put`, `binary` and `bye`.

```bat
ftp ftp.example.com
```

### FTYPE
**Internal · Admin to change.** Shows or sets the command used to open a file type. See [ASSOC](#assoc).

```bat
ftype txtfile
ftype txtfile=%SystemRoot%\system32\NOTEPAD.EXE %1
```

## G

### GETMAC
**External.** Shows network adapter MAC addresses.

```bat
getmac /v /fo list
getmac /s PC01
```

### GOTO
**Internal.** Jumps to a label in a batch file. `goto :eof` ends the script or subroutine.

```bat
@echo off
if not exist data.txt goto :missing
echo Found it
goto :eof

:missing
echo data.txt was not found
```

### GPRESULT
**External · Admin for computer settings.** Shows which Group Policy settings apply.

```bat
gpresult /r
gpresult /h C:\Temp\policy.html /f
```

### GPUPDATE
**External.** Refreshes Group Policy. `/force` reapplies every setting.

```bat
gpupdate
gpupdate /force
```

## H

### HELP
**External.** Lists common commands, or shows help for one.

```bat
help
help copy
```

### HOSTNAME
**External.** Shows the computer name.

```bat
hostname
```

## I

### ICACLS
**External.** ⚠️ Shows, changes, saves and restores file permissions. Save the current permissions before large changes. Rights include `F` full, `M` modify, `RX` read and execute, `R` read and `W` write. `(OI)(CI)` makes files and subfolders inherit the permission.

```bat
icacls C:\Data

:: Save permissions, and restore them later
icacls C:\Data\* /save C:\Temp\acl.txt /t
icacls C:\Data /restore C:\Temp\acl.txt

:: Grant and remove access
icacls C:\Data /grant "CONTOSO\Sam:(OI)(CI)M"
icacls C:\Data /remove "CONTOSO\Sam"

:: Reset to inherited permissions
icacls C:\Data /reset /t
```

### IEXPRESS
**External.** Opens a wizard that builds self-extracting packages.

```bat
iexpress
```

### IF
**Internal.** Runs a command only when a condition is true. `/i` ignores case. Numeric comparisons are `EQU`, `NEQ`, `LSS`, `LEQ`, `GTR` and `GEQ`. `ELSE` must be on the same line as the closing bracket.

```bat
if exist report.txt (
    echo Found
) else (
    echo Missing
)

if /i "%USERNAME%"=="sam" echo Hello Sam
if not defined JAVA_HOME echo JAVA_HOME is not set
if %ERRORLEVEL% NEQ 0 echo The last command failed
```

### IPCONFIG
**External.** Shows network settings, renews DHCP addresses and manages the DNS cache. ⚠️ `/release` disconnects you, so avoid it over a remote session.

```bat
ipconfig
ipconfig /all
ipconfig /release
ipconfig /renew
ipconfig /flushdns
ipconfig /displaydns
```

## K

### KLIST
**External.** Lists or clears cached Kerberos tickets. Useful on domain-joined PCs after group membership changes.

```bat
klist
klist purge
```

## L

### LABEL
**External · Admin.** Changes a drive's name.

```bat
label D: Backup
```

### LODCTR
**External · Admin.** Registers performance counters. `/r` rebuilds them from the system's stored settings.

```bat
lodctr /q
lodctr /r
```

### LOGMAN
**External · Admin.** Creates and manages performance logs and traces.

```bat
logman query
logman create counter CpuLog -c "\Processor(_Total)\% Processor Time" -si 5 -o C:\PerfLogs\cpu
logman start CpuLog
logman stop CpuLog
logman delete CpuLog
```

### LOGOFF
**External.** ⚠️ Signs out a session straight away. Unsaved work is lost. Find session IDs with [QUERY](#query).

```bat
logoff
logoff 2 /server:Server01
```

## M

### MAKECAB
**External.** Compresses files into a cabinet (`.cab`) file.

```bat
makecab report.txt report.cab
```

### MANAGE-BDE
**External · Admin.** ⚠️ Manages BitLocker drive encryption. Store the recovery key somewhere other than the encrypted drive.

```bat
manage-bde -status
manage-bde -protectors -get C:

:: Pause protection, e.g. before a firmware update, then resume it
manage-bde -protectors -disable C:
manage-bde -protectors -enable C:
```

### MD / MKDIR
**Internal.** Creates folders, including any missing parent folders.

```bat
md Backup
md "C:\Projects\2026\Client Files"
```

### MKLINK
**Internal · Admin, or Developer Mode, for symbolic links.** Creates links. The new link name comes first and the existing target second.

```bat
:: File link, folder link, junction and hard link
mklink link.txt C:\Data\original.txt
mklink /d C:\Link D:\RealFolder
mklink /j C:\Junction D:\RealFolder
mklink /h hard.txt original.txt
```

### MODE
**External.** Configures devices and the console window.

```bat
mode

:: Console of 120 columns by 40 lines
mode con cols=120 lines=40

:: Serial port
mode COM1: baud=9600 parity=n data=8 stop=1
```

### MORE
**External.** Shows output one screen at a time. Press Space for the next page and `Q` to quit.

```bat
more longfile.txt
dir /s | more
```

### MOUNTVOL
**External · Admin.** Creates, deletes or lists volume mount points.

```bat
mountvol

:: Give the EFI system partition the letter S:, then remove it
mountvol S: /s
mountvol S: /d
```

### MOVE
**Internal.** Moves files, or renames folders. `/y` overwrites without asking.

```bat
move report.docx D:\Archive\
move /y *.log D:\Logs\
move OldFolder NewFolder
```

### MSG
**External · Optional.** Sends a pop-up message to signed-in users. Not included in Home editions.

```bat
msg * "The server restarts in 10 minutes"
msg sam /server:PC01 "Please save your work"
```

### MSIEXEC
**External · Admin for most installs.** Installs, repairs or removes `.msi` packages.

```bat
msiexec /i app.msi

:: Silent install, no restart, with a log
msiexec /i app.msi /qn /norestart /l*v C:\Temp\install.log

msiexec /x app.msi
```

### MSINFO32
**External.** Opens System Information, or saves a report.

```bat
msinfo32
msinfo32 /report C:\Temp\sysinfo.txt
```

### MSTSC
**External.** Opens Remote Desktop Connection.

```bat
mstsc /v:PC01
mstsc /v:PC01 /w:1600 /h:900
mstsc /v:Server01 /admin
```

## N

### NBTSTAT
**External.** Shows NetBIOS over TCP/IP names and statistics. Mostly useful on older networks.

```bat
nbtstat -n
nbtstat -A 192.168.1.50
```

### NET
**External · Admin for changes.** A family of commands for users, groups, shares and services.

| Command | Purpose | Example |
|---|---|---|
| `NET ACCOUNTS` | Password and logon rules | `net accounts` |
| `NET COMPUTER` | Add or remove domain computers (domain controllers only) | `net computer \\PC01 /add` |
| `NET CONFIG` | Workstation or server settings | `net config workstation` |
| `NET FILE` | Files others have open on your shares | `net file` |
| `NET GROUP` | Domain groups | `net group "Domain Admins" /domain` |
| `NET HELPMSG` | Explain an error number | `net helpmsg 5` |
| `NET LOCALGROUP` | Local groups | `net localgroup Administrators` |
| `NET SESSION` | Computers connected to this one | `net session` |
| `NET SHARE` | Shared folders | `net share Data=C:\Data /grant:CONTOSO\Sam,READ` |
| `NET START` | Start or list services | `net start Spooler` |
| `NET STATISTICS` | Workstation or server statistics | `net statistics workstation` |
| `NET STOP` | Stop a service | `net stop Spooler` |
| `NET TIME` | Show another computer's time | `net time \\Server01` |
| `NET USE` | Map network drives | `net use Z: \\Server01\Data /persistent:yes` |
| `NET USER` | User accounts | `net user` |
| `NET VIEW` | Shares on another computer | `net view \\Server01` |

```bat
:: Create a user; * prompts for the password without showing it
net user sam * /add
net localgroup "Remote Desktop Users" sam /add

:: Disconnect a mapped drive
net use Z: /delete
```

### NETSH
**External · Admin for changes.** Configures network adapters, the firewall and Wi-Fi. ⚠️ Changing an address or firewall rule remotely can cut off your own connection.

```bat
netsh interface ip show config
netsh wlan show profiles

:: Set a static address, then return to DHCP
netsh interface ip set address "Ethernet" static 192.168.1.20 255.255.255.0 192.168.1.1
netsh interface ip set address "Ethernet" dhcp

:: Allow inbound TCP port 8080
netsh advfirewall firewall add rule name="Web 8080" dir=in action=allow protocol=TCP localport=8080

:: Reset the network stack, then restart the PC
netsh winsock reset
netsh int ip reset
```

### NETSTAT
**External · Admin for `-b`.** Shows network connections and listening ports.

```bat
:: All connections, numeric, with process IDs
netstat -ano

:: What is using port 443?
netstat -ano | findstr ":443"

:: Show program names
netstat -b
```

### NSLOOKUP
**External.** Queries DNS servers.

```bat
nslookup example.com

:: Ask a specific DNS server
nslookup example.com 1.1.1.1

:: Mail server records
nslookup -type=mx example.com
```

## O

### OPENFILES
**External · Admin.** Lists or disconnects files opened remotely through shared folders.

```bat
openfiles /query /fo table
openfiles /disconnect /id 123
```

## P

### PATH
**Internal.** Shows or sets the program search path for the current window only.

```bat
path
path %PATH%;C:\Tools
```

### PATHPING
**External.** Combines `PING` and `TRACERT` to show packet loss at each hop. Takes several minutes.

```bat
pathping -n example.com
```

### PAUSE
**Internal.** Waits for a key press.

```bat
echo Insert the USB drive
pause
```

### PERFMON
**External.** Opens Performance Monitor and related tools.

```bat
perfmon
perfmon /res
perfmon /rel

:: 60-second diagnostics report
perfmon /report
```

### PING
**External.** Tests whether a computer replies. Some systems block ping, so no reply does not prove that a computer is offline.

```bat
ping example.com
ping -n 10 192.168.1.1

:: Keep going until Ctrl+C
ping -t 192.168.1.1

:: Force IPv4
ping -4 example.com
```

### PKTMON
**External · Admin.** Windows' built-in packet capture tool. Captures can contain private data.

```bat
pktmon filter add -p 443
pktmon start --capture
pktmon stop
pktmon etl2pcap PktMon.etl -o capture.pcapng
pktmon filter remove
```

### PNPUTIL
**External · Admin for changes.** Lists, installs and removes driver packages.

```bat
pnputil /enum-drivers
pnputil /export-driver * C:\DriverBackup
pnputil /add-driver C:\Drivers\*.inf /subdirs /install
pnputil /delete-driver oem12.inf /uninstall
```

### POPD
**Internal.** Returns to the folder saved by [PUSHD](#pushd).

```bat
popd
```

### POWERCFG
**External · Admin for some reports.** Manages power plans, sleep and battery reports.

```bat
powercfg /list
powercfg /batteryreport /output C:\Temp\battery.html
powercfg /energy

:: What woke the PC, and what can wake it?
powercfg /lastwake
powercfg /devicequery wake_armed

:: Turn hibernation off
powercfg /hibernate off
```

### POWERSHELL
**External.** Starts Windows PowerShell. The newer PowerShell 7 is a separate install that runs as `pwsh`.

```bat
powershell -NoProfile -Command "Get-Date"
powershell -NoProfile -File script.ps1
```

### PRINT
**External.** Sends a text file to a printer.

```bat
print /d:\\Server01\Printer1 notes.txt
```

### PRINTBRM
**External · Admin.** Backs up and restores print queues, drivers and ports.

```bat
cd /d %WINDIR%\System32\spool\tools
printbrm -b -f C:\Temp\printers.printerExport
printbrm -r -f C:\Temp\printers.printerExport
```

### PRNMNGR and related scripts
**External · Legacy.** VBScript tools for printers: `prnmngr` (printers), `prncnfg` (settings), `prnport` (ports), `prndrvr` (drivers), `prnjobs` (jobs) and `prnqctl` (pause, resume and test pages). VBScript is deprecated. The folder `en-US` varies with your language.

```bat
cd /d %WINDIR%\System32\Printing_Admin_Scripts\en-US
cscript prnmngr.vbs -l
cscript prnjobs.vbs -l
```

### PROMPT
**Internal.** Changes the prompt text. `$P` is the path, `$G` is `>`, `$T` the time and `$_` a new line. With no value it resets.

```bat
prompt $T $P$G
prompt
```

### PUSHD
**Internal.** Saves the current folder, then moves to another. Given a network path, it maps a temporary drive letter.

```bat
pushd C:\Temp
pushd \\Server01\Data
popd
```

## Q

### QUERY
**External · Optional.** Shows sessions, users and processes on a PC or Remote Desktop server. Not included in Home editions. `quser`, `qwinsta` and `qprocess` are short forms.

```bat
query user
query session /server:Server01
query process *
```

## R

### RASDIAL
**External.** Connects or disconnects a saved VPN or dial-up connection.

```bat
rasdial
rasdial "Work VPN"
rasdial "Work VPN" /disconnect
```

### RASPHONE
**External.** Opens the VPN and dial-up connection window.

```bat
rasphone -d "Work VPN"
```

### RD / RMDIR
**Internal.** ⚠️ Removes a folder. `/s` also deletes everything inside it, bypassing the Recycle Bin, and `/q` skips the confirmation.

```bat
rd EmptyFolder
rd /s "C:\Temp\Old Project"
```

### REAGENTC
**External · Admin.** Manages the Windows Recovery Environment.

```bat
reagentc /info
reagentc /enable

:: Start in recovery at the next restart
reagentc /boottore
```

### RECOVER
**External.** Salvages the readable parts of one file on a damaged disk. It does not restore deleted files.

```bat
recover D:\Docs\report.txt
```

### REG
**External · Admin for system keys.** ⚠️ Reads and changes the registry. Export a key before editing it.

```bat
reg query "HKCU\Environment"
reg export "HKCU\Software\MyApp" C:\Temp\myapp.reg

reg add "HKCU\Software\MyApp" /v Theme /t REG_SZ /d Dark /f
reg delete "HKCU\Software\MyApp" /v Theme /f

reg import C:\Temp\myapp.reg
```

### REGEDIT
**External · Admin.** Opens Registry Editor or imports a `.reg` file. `/s` imports without prompting.

```bat
regedit
regedit /s settings.reg
```

### REGINI
**External · Admin.** ⚠️ Changes registry values and permissions from a script file. `REG` is easier for most tasks.

```bat
regini settings.txt
```

### REGSVR32
**External · Admin.** Registers or unregisters a DLL. Only use it with files you trust.

```bat
regsvr32 mycontrol.dll
regsvr32 /u mycontrol.dll
```

### RELOG
**External.** Converts performance logs to another format or sample rate.

```bat
relog cpu.blg -f csv -o cpu.csv
```

### REM and ::
**Internal.** Adds a comment to a batch file. `::` is a common shortcut, but use `REM` inside bracketed blocks, where `::` can cause errors.

```bat
rem This is a comment
:: So is this
```

### REN / RENAME
**Internal.** Renames files or folders in place. The new name must not include a path.

```bat
ren old.txt new.txt
ren *.jpeg *.jpg
```

### REPLACE
**External.** Replaces matching files in another folder, or adds only the missing ones.

```bat
:: Replace existing copies in D:\Site and its subfolders
replace C:\New\*.html D:\Site /s

:: Add only files that are not already there
replace C:\New\*.html D:\Site /a
```

### RESET SESSION
**External · Optional.** ⚠️ Ends a Remote Desktop session. Unsaved work is lost. `rwinsta` is the short form.

```bat
query session /server:Server01
reset session 3 /server:Server01
```

### ROBOCOPY
**External.** Robust file copying for folders, backups and large transfers. ⚠️ `/mir` **deletes** destination files that are not in the source, so preview with `/l` first.

```bat
:: Copy a folder and all its subfolders
robocopy C:\Data D:\Backup /e

:: Preview a mirror, then run it with a log
robocopy C:\Data D:\Backup /mir /l
robocopy C:\Data D:\Backup /mir /r:2 /w:5 /log:C:\Temp\copy.log

:: Skip certain folders and files
robocopy C:\Data D:\Backup /e /xd node_modules .git /xf *.tmp

:: 16 threads, restartable
robocopy C:\Data \\Server01\Backup /e /z /mt:16
```

Exit codes below 8 mean success (`0` nothing to copy, `1` files copied). Codes of 8 or more mean something failed:

```bat
robocopy C:\Data D:\Backup /e
if %ERRORLEVEL% GEQ 8 echo Copy failed
```

### ROUTE
**External · Admin for changes.** Shows or edits the network routing table. `-p` keeps a route after a restart.

```bat
route print
route -p add 10.10.0.0 mask 255.255.0.0 192.168.1.1
route delete 10.10.0.0
```

### RUNAS
**External.** Runs a program as another user. It prompts for the password.

```bat
runas /user:CONTOSO\admin cmd
runas /user:%COMPUTERNAME%\Administrator "notepad C:\Temp\file.txt"

:: Use other credentials for network access only
runas /netonly /user:CONTOSO\sam "mmc.exe"
```

### RUNDLL32
**External.** Runs a function in a DLL. Mostly used for Windows shortcuts.

```bat
:: Lock the PC
rundll32 user32.dll,LockWorkStation

:: Open the environment variables window
rundll32 sysdm.cpl,EditEnvironmentVariables
```

## S

### SC
**External · Admin for changes.** Manages services. A space is **required after** each `=`. In Windows PowerShell type `sc.exe`, because `sc` means something else there.

```bat
sc query
sc query Spooler
sc qc Spooler
sc stop Spooler
sc start Spooler
sc config Spooler start= demand

:: Create and delete a service
sc create MyService binPath= "C:\Apps\service.exe" start= auto
sc delete MyService
```

### SCHTASKS
**External · Admin for some tasks.** Creates and manages scheduled tasks.

```bat
schtasks /query /fo list

:: Every day at 2 am
schtasks /create /tn "Nightly Backup" /tr "C:\Scripts\backup.bat" /sc daily /st 02:00

:: Every Monday
schtasks /create /tn "Weekly Report" /tr "C:\Scripts\report.bat" /sc weekly /d MON /st 08:00

schtasks /run /tn "Nightly Backup"
schtasks /delete /tn "Nightly Backup"
```

### SECEDIT
**External · Admin.** Exports, analyses or applies local security settings.

```bat
secedit /export /cfg C:\Temp\security.inf
```

### SET
**Internal.** Shows or sets variables for the current window. `/a` does arithmetic and `/p` asks for input. Do not put spaces around `=`.

```bat
set
set "NAME=Sam"
echo %NAME%

set /a total=5*3
set /p "AGE=How old are you? "
```

Working with text:

```bat
set "text=Hello World"

:: First five characters: Hello
echo %text:~0,5%

:: Replace text: Hello CMD
echo %text:World=CMD%
```

### SETLOCAL
**Internal.** Keeps variable changes inside a batch file. `EnableDelayedExpansion` lets you read variables with `!name!`, which is needed when a value changes inside a loop.

```bat
@echo off
setlocal EnableDelayedExpansion
set count=0
for %%f in (*.txt) do set /a count+=1 & echo !count!: %%f
endlocal
```

### SETX
**External · Admin for `/m`.** Saves a variable permanently. It takes effect in **new** windows, not the current one. ⚠️ Values are cut off at 1024 characters, so do not use `setx PATH "%PATH%;..."`; you could lose part of your path. Edit `PATH` in System Properties instead.

```bat
setx PROJECTS "D:\Projects"
setx APP_MODE "production" /m
```

### SFC
**External · Admin.** Checks protected Windows files and repairs them. If it cannot fix everything, run the [DISM](#dism) repair and try again.

```bat
sfc /scannow
sfc /verifyonly
```

### SHIFT
**Internal.** Moves batch file arguments down one place, so `%2` becomes `%1`.

```bat
@echo off
:loop
if "%~1"=="" exit /b
echo Argument: %~1
shift
goto :loop
```

### SHUTDOWN
**External.** Shuts down, restarts or signs out. ⚠️ A delay greater than 0 forces apps to close.

```bat
:: Shut down now, or restart now
shutdown /s /t 0
shutdown /r /t 0

:: Restart in 10 minutes with a message, then cancel it
shutdown /r /t 600 /c "Restarting for updates"
shutdown /a

:: Sign out; hibernate
shutdown /l
shutdown /h

:: Restart into firmware (UEFI) settings; needs admin
shutdown /r /fw /t 0
```

### SLMGR
**External · Admin for changes.** Shows and manages Windows activation.

```bat
slmgr /xpr
slmgr /dli
slmgr /ato
```

### SORT
**External.** Sorts lines of text. It sorts as text, so `10` comes before `2`.

```bat
sort names.txt
sort /r names.txt /o sorted.txt

:: Sort from the 10th character of each line
sort /+10 data.txt
```

### SSH
**External.** Secure remote login. `scp` and `sftp` transfer files. Included with current Windows 10 and 11 releases as OpenSSH Client.

```bat
ssh sam@server.example.com
ssh-keygen -t ed25519
scp report.pdf sam@server.example.com:/home/sam/
```

### START
**Internal.** Opens a program, file or website in a new window. The first quoted text is the window **title**, so put `""` before a quoted path.

```bat
start notepad
start https://github.com
start "" "C:\Program Files\App\app.exe"

:: Wait for the program to close
start /wait "" setup.exe
start "" /min backup.bat
```

### SUBST
**External.** Gives a folder its own drive letter until you sign out.

```bat
subst P: C:\Projects
subst
subst P: /d
```

### SUDO
**External · Optional.** Runs one command as administrator. Available from Windows 11 version 24H2, and must first be turned on in Settings.

```bat
sudo netstat -b
```

### SYSTEMINFO
**External.** Shows Windows version, hardware, updates and network details.

```bat
systeminfo
systeminfo | findstr /b /c:"OS Name" /c:"OS Version"
systeminfo /s PC01
```

## T

### TAKEOWN
**External · Admin.** ⚠️ Takes ownership of files you cannot access. Do not use it on Windows system folders. You usually need [ICACLS](#icacls) afterwards to grant yourself access.

```bat
takeown /f "D:\OldProfile" /r /d y
icacls "D:\OldProfile" /grant "%USERNAME%:F" /t
```

### TAR
**External.** Creates and extracts archives, including `.zip`. Included with Windows 10 version 1803 and later.

```bat
:: Create, list and extract a zip
tar -a -c -f backup.zip Documents
tar -t -f backup.zip
tar -x -f backup.zip -C C:\Temp

:: Create a .tar.gz
tar -c -z -f backup.tar.gz Documents
```

### TASKKILL
**External.** ⚠️ Stops programs. `/f` forces them to close, losing unsaved work. `/t` includes child processes.

```bat
taskkill /im notepad.exe
taskkill /pid 1234
taskkill /f /t /im app.exe
```

### TASKLIST
**External.** Lists running processes.

```bat
tasklist
tasklist /svc
tasklist /fi "imagename eq chrome.exe"

:: Processes using more than 500 MB (value is in KB)
tasklist /fi "memusage gt 512000"
```

### TELNET
**External · Optional.** Unencrypted remote terminal, often used to test whether a port is open. Enable it with [DISM](#dism) first, or use the PowerShell alternative below.

```bat
telnet server01 25
powershell -Command "Test-NetConnection server01 -Port 25"
```

### TIME
**Internal · Admin to change.** Shows or sets the time.

```bat
time /t
```

### TIMEOUT
**External.** Waits a number of seconds. `/nobreak` ignores key presses other than Ctrl+C.

```bat
timeout /t 10
timeout /t 10 /nobreak > nul
```

### TITLE
**Internal.** Sets the window title.

```bat
title Nightly Backup
```

### TRACERT
**External.** Shows the route to another computer. `-d` skips name lookups and is faster.

```bat
tracert example.com
tracert -d 8.8.8.8
```

### TREE
**External.** Draws the folder structure. `/f` includes files and `/a` uses plain characters, which suits README files.

```bat
tree C:\Projects
tree /f /a > structure.txt
```

### TSCON
**External · Optional.** Connects to another Remote Desktop session on the same machine.

```bat
tscon 2
```

### TSDISCON
**External · Optional.** Disconnects a Remote Desktop session but leaves its programs running.

```bat
tsdiscon
```

### TSKILL
**External · Optional.** ⚠️ Ends a process by ID or name, without `.exe`. `TASKKILL` is more widely available.

```bat
tskill 1234
tskill notepad
```

### TYPE
**Internal.** Shows the contents of a text file.

```bat
type notes.txt
type *.log > combined.txt
```

### TYPEPERF
**External.** Shows live performance counters or saves them to a file. In a batch file, write `%%` for each `%`.

```bat
:: Five CPU readings
typeperf "\Processor(_Total)\% Processor Time" -sc 5

:: Available memory every 10 seconds for 60 readings
typeperf "\Memory\Available MBytes" -si 10 -sc 60 -o memory.csv
```

### TZUTIL
**External.** Shows or sets the time zone.

```bat
tzutil /g
tzutil /l
tzutil /s "E. Australia Standard Time"
```

## V

### VER
**Internal.** Shows the Windows version.

```bat
ver
```

### VERIFIER
**External · Admin.** ⚠️ Stress-tests drivers to find faulty ones. It can deliberately crash Windows and cause a restart loop; `verifier /reset` in Safe Mode turns it off.

```bat
verifier /querysettings
verifier /reset
```

### VERIFY
**Internal.** Turns verification of disk writes on or off.

```bat
verify
verify on
```

### VOL
**Internal.** Shows a drive's label and serial number.

```bat
vol C:
```

### VSSADMIN
**External · Admin.** ⚠️ Manages shadow copies, which System Restore and many backup tools rely on. Deleting them removes restore points. `create shadow` is available on Windows Server only.

```bat
vssadmin list shadows
vssadmin list shadowstorage
vssadmin list writers
```

## W

### W32TM
**External · Admin for changes.** Manages Windows time synchronisation.

```bat
w32tm /query /status
w32tm /query /source
w32tm /resync
```

### WAITFOR
**External.** Sends or waits for a signal between computers or scripts.

```bat
:: Window 1: wait up to 60 seconds
waitfor /t 60 BackupDone

:: Window 2: send the signal
waitfor /si BackupDone
```

### WBADMIN
**External · Admin.** Backs up and restores volumes and files. Some options are Windows Server only.

```bat
wbadmin get versions
wbadmin start backup -backupTarget:E: -include:C: -allCritical -quiet
```

### WECUTIL
**External · Admin.** Manages subscriptions that collect events from other computers.

```bat
wecutil qc
wecutil es
```

### WEVTUTIL
**External · Admin for some logs.** Lists, searches and exports event logs. ⚠️ `cl` clears a log, so export it first and follow your organisation's retention rules.

```bat
wevtutil el

:: The newest 10 System errors, as text
wevtutil qe System /q:"*[System[(Level=2)]]" /c:10 /rd:true /f:text

wevtutil epl System C:\Temp\system.evtx
```

### WHERE
**External.** Finds files, by default in the current folder and `PATH`. In Windows PowerShell type `where.exe`.

```bat
where python
where /r C:\Projects *.sln
```

### WHOAMI
**External.** Shows the current user, groups and privileges.

```bat
whoami
whoami /groups
whoami /priv
```

### WINGET
**External.** The Windows Package Manager. Installs, updates and removes apps.

```bat
winget search vlc
winget install --id Git.Git -e
winget list
winget upgrade
winget upgrade --all
winget uninstall --id Git.Git -e

:: Save and restore your app list
winget export -o apps.json
winget import -i apps.json
```

### WINRM
**External · Admin.** Configures Windows Remote Management. `quickconfig` starts the service and opens a firewall exception.

```bat
winrm quickconfig
winrm enumerate winrm/config/listener
```

### WINRS
**External.** Runs a command on a remote computer where WinRM is enabled.

```bat
winrs -r:Server01 ipconfig /all
```

### WINSAT
**External · Admin.** Measures system performance.

```bat
winsat disk -drive c
winsat mem
```

### WMIC
**External · Legacy.** Queried hardware and system details. Microsoft has **removed it from supported versions of Windows 11**, so replace it in scripts with PowerShell's `Get-CimInstance`.

```bat
:: Old
wmic bios get serialnumber

:: New
powershell -NoProfile -Command "(Get-CimInstance Win32_BIOS).SerialNumber"
powershell -NoProfile -Command "Get-CimInstance Win32_LogicalDisk | Select-Object DeviceID,Size,FreeSpace"
```

### WPR
**External · Admin.** Records detailed performance traces, which open in Windows Performance Analyzer.

```bat
wpr -profiles
wpr -start GeneralProfile
wpr -stop C:\Temp\trace.etl
```

### WSCRIPT
**External · Legacy.** Runs VBScript or JScript files with pop-up windows. See [CSCRIPT](#cscript) for console output.

```bat
wscript script.vbs
```

### WSL
**External · Optional.** Runs Linux inside Windows.

```bat
wsl --install
wsl --list --verbose
wsl ls -la
wsl --shutdown
```

## X

### XCOPY
**External.** Copies files and folders. [ROBOCOPY](#robocopy) is better for large or repeated jobs.

```bat
:: Copy all subfolders, including empty ones; treat the target as a folder
xcopy C:\Data D:\Backup /e /i

:: Only files changed on or after a date (month-day-year)
xcopy C:\Data D:\Backup /s /i /d:12-01-2026
```

## Windows Server and Active Directory tools

These come with Windows Server roles or the Remote Server Administration Tools (RSAT). Most need admin rights, and many change the whole domain, so test first.

| Command | Purpose | Example |
|---|---|---|
| `CSVDE` | Export or import AD objects as CSV | `csvde -f users.csv -r "(objectClass=user)"` |
| `DCDIAG` | Test domain controller health | `dcdiag /v` |
| `DFSDIAG` | Test DFS namespaces | `dfsdiag /testdcs` |
| `DFSRMIG` | Show or change SYSVOL migration state | `dfsrmig /getglobalstate` |
| `DISKSHADOW` | Manage shadow copies interactively | `diskshadow` |
| `DNSCMD` | Manage DNS servers | `dnscmd Server01 /enumzones` |
| `DSACLS` | View or change AD permissions | `dsacls "OU=Sales,DC=contoso,DC=com"` |
| `DSADD` | Add AD objects | `dsadd ou "OU=Sales,DC=contoso,DC=com"` |
| `DSGET` | Show properties of an AD object | `dsget user "CN=Sam,OU=Sales,DC=contoso,DC=com" -email` |
| `DSMGMT` | Manage AD LDS partitions and roles | `dsmgmt` |
| `DSMOD` | Change AD objects | `dsmod user "CN=Sam,OU=Sales,DC=contoso,DC=com" -disabled yes` |
| `DSMOVE` | Move or rename AD objects | `dsmove "CN=Sam,OU=Sales,DC=contoso,DC=com" -newparent "OU=HR,DC=contoso,DC=com"` |
| `DSQUERY` | Search AD | `dsquery user -name Sam*` |
| `DSRM` | ⚠️ Delete AD objects | `dsrm "CN=OldPC,OU=PCs,DC=contoso,DC=com"` |
| `KTPASS` | Create Kerberos keytab files | `ktpass /?` |
| `LDIFDE` | Export or import AD objects as LDIF | `ldifde -f export.ldf -r "(objectClass=group)"` |
| `NETDOM` | Manage domain membership and trusts | `netdom query fsmo` |
| `NLTEST` | Test domain controllers and trusts | `nltest /dsgetdc:contoso.com` |
| `NTDSUTIL` | ⚠️ Maintain the AD database | `ntdsutil` |
| `REPADMIN` | Check AD replication | `repadmin /replsummary` |
| `SETSPN` | Manage service principal names | `setspn -L Server01` |
| `WDSUTIL` | Manage Windows Deployment Services | `wdsutil /get-server /show:config` |

## Sysinternals and other downloads

These are not included with Windows. Download them only from Microsoft. The Sysinternals tools ask you to accept a licence on first use.

| Command | Purpose | Example |
|---|---|---|
| `COREINFO` | Show processor features | `coreinfo` |
| `DEVCON` | Manage devices (Windows Driver Kit); see also `PNPUTIL` | `devcon status *` |
| `LGPO` | Back up or apply local Group Policy | `lgpo /b C:\Temp` |
| `PORTQRY` | Test TCP and UDP ports | `portqry -n Server01 -p tcp -e 443` |
| `PROCDUMP` | Save a process memory dump | `procdump -ma 1234 C:\Temp` |
| `PSEXEC` | Run a program on another computer | `psexec \\PC01 ipconfig` |
| `PSFILE` | List files opened remotely | `psfile \\Server01` |
| `PSGETSID` | Show a computer or user SID | `psgetsid Server01` |
| `PSINFO` | Show system information | `psinfo \\PC01` |
| `PSKILL` | ⚠️ Stop a process | `pskill \\PC01 notepad` |
| `PSLIST` | List processes | `pslist \\PC01` |
| `PSLOGGEDON` | Show who is signed in | `psloggedon \\PC01` |
| `PSLOGLIST` | Read event logs | `psloglist -n 10 system` |
| `PSPASSWD` | Change an account password | `pspasswd /?` |
| `PSPING` | Test latency, including to a TCP port | `psping Server01:443` |
| `PSSERVICE` | Manage services | `psservice \\PC01 query Spooler` |
| `PSSHUTDOWN` | ⚠️ Shut down a computer | `psshutdown -r -t 60 \\PC01` |
| `PSSUSPEND` | Pause or resume a process | `pssuspend 1234` |
| `STRINGS` | Show readable text in a binary | `strings app.exe` |
| `SYSMON` | Log detailed system activity | `sysmon -c` |

## Retired and legacy commands

You may meet these in old scripts and Windows Resource Kits. Most are missing from current Windows, so each has an up-to-date alternative.

| Old command | What it did | Use this now |
|---|---|---|
| `ADDUSERS` | Added or listed users from a CSV | `net user` or PowerShell `New-LocalUser` |
| `APPEND` | Let programs open files in other folders | Full paths, or `pushd C:\Data` |
| `ASSOCIAT` | Changed file associations | `assoc .log` |
| `AT` | Scheduled jobs | `schtasks /query` |
| `BOOTCFG` | Edited `boot.ini` | `bcdedit /enum` |
| `BROWSTAT` | Diagnosed the network browser service | `net view \\Server01` |
| `CACLS`, `XCACLS` | Changed file permissions | `icacls C:\Data` |
| `COMPRESS` | Compressed single files | `makecab report.txt report.cab` |
| `CSCCMD` | Managed Offline Files | Sync Center in Control Panel |
| `DELPROF` | Deleted old user profiles | System Properties > User Profiles |
| `DELTREE` | ⚠️ Deleted a folder tree | `rd /s C:\Temp\Old` |
| `DIRQUOTA` | Managed folder quotas | PowerShell `Get-FsrmQuota` (Server) |
| `DIRUSE`, `DISKUSE` | Showed folder sizes | Sysinternals `du -l 1 C:\Users` |
| `DISKCOMP`, `DISKCOPY` | Compared or copied floppy disks | `robocopy A:\ C:\Floppy /e` |
| `EDIT` | 16-bit text editor; a new Microsoft Edit now uses the same name | `edit notes.txt` where installed, or `notepad notes.txt` |
| `EXTRACT` | Extracted cabinet files | `expand file.cab -F:* C:\Temp` |
| `FREEDISK` | Checked free disk space | `fsutil volume diskfree C:` |
| `GRAFTABL` | Displayed extended characters | `chcp 65001` |
| `IFMEMBER` | Tested group membership | `whoami /groups` |
| `INUSE` | Replaced files in use | Restart, then replace the file |
| `LOGTIME` | Logged a timestamp | `echo %DATE% %TIME% >> log.txt` |
| `MAPISEND` | Sent email | An email service or its API |
| `MBSACLI` | Scanned for missing updates | Windows Update |
| `MOVEUSER` | Moved a profile to another account | User State Migration Tool |
| `MSDT` | Ran troubleshooters | Get Help app |
| `NOW` | Printed the date and time | `echo %DATE% %TIME%` |
| `NTBACKUP` | Backed up files | `wbadmin get versions` |
| `NTRIGHTS` | Changed user rights | `secpol.msc` |
| `PERMS` | Showed a user's file permissions | `icacls C:\Data` |
| `QGREP` | Searched text | `findstr /i "error" app.log` |
| `RMTSHARE` | Managed remote shares | PowerShell `Get-SmbShare -CimSession Server01` |
| `SHORTCUT` | Created `.lnk` files | PowerShell with `WScript.Shell` |
| `SLEEP` | Waited some seconds | `timeout /t 10` |
| `SUBINACL` | Changed permissions in bulk | `icacls C:\Data /t` |
| `TLIST`, `KILL` | Listed or stopped processes | `tasklist`, `taskkill /pid 1234` |
| `TOUCH` | Updated a file's timestamp | `copy /b file.txt +,,` |
| `WINDIFF` | Compared files visually | `fc /n old.txt new.txt` |
| `WINMSD` | Showed system information | `msinfo32` |
| `WUAUCLT` | Triggered Windows Update checks | Settings > Windows Update |

## Further reading

- [Microsoft Learn: Windows Commands](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands) – official reference
- [SS64: Windows CMD](https://ss64.com/nt/) – detailed A–Z index with syntax and tips
- [Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/) – official downloads
- [WMIC removal from Windows](https://support.microsoft.com/help/5067470) – timeline and migration advice
