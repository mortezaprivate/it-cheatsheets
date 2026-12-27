# NTFS (New Technology File System)

The default file system for Windows system drives. It controls how files are stored and organised.

## Key features

- **Permissions:** control who can read, change or run each file
- **Encryption (EFS):** encrypts files and folders (not on Home editions)
- **Compression:** shrinks files to save space
- **Journaling:** logs changes to help recover after a crash
- **Large files:** no 4 GB file size limit, unlike FAT32

## Alternate Data Streams (ADS)

Extra, named data attached to a file. It isn't shown when you open the file normally.

- `test.txt` is the normal content (the unnamed stream)
- `test.txt:secret` is an extra stream called "secret"

### Why it matters in security

- Malware can hide data or code in a stream
- Windows uses the `Zone.Identifier` stream to mark files downloaded from the internet

### Commands

```powershell
# Write a stream
Set-Content test.txt -Stream secret -Value "hidden"

# List all streams
Get-Item test.txt -Stream *

# Read a stream
Get-Content test.txt -Stream secret

# Delete a stream
Remove-Item test.txt -Stream secret
```

## Hands-on lab

[Practical: Hiding and Finding Data with ADS](../cybersecurity/practical/ads-demo.md)
