# Practical: Hiding and Finding Data with ADS

**Date:** 27/12/2026
**Tools:** PowerShell, Windows (NTFS drive)
**Background:** [NTFS and ADS notes](../../windows/ntfs.md)

## Goal

Hide text in an Alternate Data Stream, then detect it.
## Screenshot of the whole project
<img width="765" height="678" alt="image" src="https://github.com/user-attachments/assets/e322d655-e087-4250-9065-981eb65a1e91" />

## Steps

### 1. Create a file and hide data in it

```powershell
Set-Content ads-demo.txt -Value "Nothing to see here"
Set-Content ads-demo.txt -Stream secret -Value "You found me!"
```

### 2. Check it the normal way

```powershell
Get-Content ads-demo.txt
Get-Item ads-demo.txt | Select-Object Name, Length
```

**Result:** 

### 3. Detect and read the hidden stream

```powershell
Get-Item ads-demo.txt -Stream * | Select-Object Stream, Length
Get-Content ads-demo.txt -Stream secret
```

**Result:** 
- The hidden content was displayed after running the previous commands. 

## What I learned

- The file size and contents looked the same after I added the hidden stream.
- `Get-Item -Stream *` revealed the stream that the normal view didn't show. 
- A file can look normal and still have hidden data attached to it, including malicious executables, so suspicious files should be checked for extra streams.
  
## How a defender would use this

- Check suspicious files for unexpected streams
- Use `Zone.Identifier` to see whether a file came from the internet

### Zone.Identifier (Mark of the Web)

A small stream Windows uses to mark where a file came from.

```powershell
Get-Content yourfile.pdf -Stream Zone.Identifier
```

| ZoneId | Meaning |
|---|---|
| 0 | Local computer |
| 1 | Local network (intranet) |
| 2 | Trusted site |
| 3 | Internet |
| 4 | Restricted site |

- `HostUrl` and `ReferrerUrl` can show where a file was downloaded from, which helps trace how malware arrived
- `Unblock-File yourfile.pdf` removes the mark, so only use it on files you trust
- **No mark doesn't mean safe:** it can be removed, and it's lost on non-NTFS drives such as most USB sticks
