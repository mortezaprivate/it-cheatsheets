# Bash Terminal Commands Cheat Sheet

A detailed reference of Bash / Linux terminal commands, with explanations and examples.

> **Where these work:** Linux, macOS (mostly; some flags differ), **WSL** (Windows Subsystem for Linux) and **Git Bash** on Windows (basic commands only). For PowerShell equivalents of common commands, see the [Git cheat sheet's PowerShell vs Bash section](../git/README.md#13-powershell-vs-bash-differences).

---

## Table of Contents

1. [Terminal Basics](#1-terminal-basics)
2. [Getting Help](#2-getting-help)
3. [Navigation](#3-navigation)
4. [Files & Folders](#4-files--folders)
5. [Viewing Files](#5-viewing-files)
6. [Wildcards & Quoting](#6-wildcards--quoting)
7. [Redirection & Pipes](#7-redirection--pipes)
8. [Searching: find & grep](#8-searching-find--grep)
9. [Text Processing](#9-text-processing)
10. [Permissions & Ownership](#10-permissions--ownership)
11. [Users & Groups](#11-users--groups)
12. [Processes & Jobs](#12-processes--jobs)
13. [System Information](#13-system-information)
14. [Disk & Storage](#14-disk--storage)
15. [Networking](#15-networking)
16. [Remote Access: ssh, scp, rsync](#16-remote-access-ssh-scp-rsync)
17. [Archives & Compression](#17-archives--compression)
18. [Package Management](#18-package-management)
19. [Services & Logs (systemd)](#19-services--logs-systemd)
20. [Scheduling Tasks (cron)](#20-scheduling-tasks-cron)
21. [Environment Variables & Shell Config](#21-environment-variables--shell-config)
22. [History & Keyboard Shortcuts](#22-history--keyboard-shortcuts)
23. [Bash Scripting Basics](#23-bash-scripting-basics)
24. [Security & SOC-Useful Commands](#24-security--soc-useful-commands)
25. [Dangerous Commands to Be Careful With](#25-dangerous-commands-to-be-careful-with)
26. [Quick Reference Table](#26-quick-reference-table)

---

## 1. Terminal Basics

### How a command is built
```
command  -options  arguments
ls       -la       /var/log
```
- **Short options** use one dash and can be combined: `ls -l -a` = `ls -la`
- **Long options** use two dashes: `ls --all`

### The prompt
```
user@hostname:~/projects$
```
| Part | Meaning |
|---|---|
| `user` | Who you're logged in as |
| `hostname` | The machine name |
| `~/projects` | Current folder (`~` = your home folder) |
| `$` | Normal user (`#` means you're **root**) |

### Special folder shortcuts
| Symbol | Meaning |
|---|---|
| `~` | Your home folder (e.g. `/home/alice`) |
| `.` | Current folder |
| `..` | Parent folder (one up) |
| `/` | Root of the whole filesystem |
| `-` | Previous folder (with `cd -`) |

### Absolute vs relative paths
| Type | Example | Starts from |
|---|---|---|
| Absolute | `/var/log/syslog` | The root `/` |
| Relative | `logs/app.log` | Your current folder |

### Important Linux folders
| Folder | Contains |
|---|---|
| `/home` | Users' home folders |
| `/root` | The root user's home folder |
| `/etc` | System configuration files |
| `/var/log` | Log files |
| `/tmp` | Temporary files (often cleared on reboot) |
| `/bin`, `/usr/bin` | Programs / commands |
| `/sbin`, `/usr/sbin` | Admin programs |
| `/opt` | Optional / third-party software |
| `/dev` | Devices (disks, etc.) |
| `/proc` | Live info about processes and the kernel |
| `/mnt`, `/media` | Mounted drives |

---

## 2. Getting Help

```bash
man ls              # full manual page (q to quit, / to search)
ls --help           # short help
help cd             # help for shell built-ins like cd, echo
whatis ls           # one-line description
apropos copy        # search manuals for a keyword
type ls             # is it an alias, built-in or program?
which python3       # where a program lives
whereis ssh         # program, source and manual locations
```
> **Tip:** install `tldr` (`sudo apt install tldr`) for short, practical examples: `tldr tar`.

---

## 3. Navigation

### `pwd`: where am I?
```bash
pwd
# /home/alice/projects
```

### `cd`: change folder
```bash
cd /var/log         # absolute path
cd projects         # relative path
cd ..               # up one level
cd ../..            # up two levels
cd ~                # home folder (or just: cd)
cd -                # back to the previous folder
```

### `ls`: list files
```bash
ls                  # basic list
ls -l               # long format (permissions, owner, size, date)
ls -a               # include hidden files (names starting with .)
ls -la              # both
ls -lh              # human-readable sizes (K, M, G)
ls -lt              # sort by time, newest first
ls -ltr             # oldest first (handy for logs)
ls -lS              # sort by size, biggest first
ls -R               # recursive (include subfolders)
ls -d */            # only folders
```

#### Reading `ls -l` output
```
-rw-r--r--  1  alice  staff  2048  Dec 13 10:22  notes.md
│└──┬────┘  │  └─┬─┘  └─┬─┘  └┬─┘  └─────┬────┘  └──┬───┘
│ permissions│ owner  group   size  modified      name
type        links
```
First character (type): `-` file, `d` directory, `l` symbolic link.

### `tree`: show folder structure
```bash
tree                # may need: sudo apt install tree
tree -L 2           # only 2 levels deep
tree -a             # include hidden files
```

---

## 4. Files & Folders

### Create
```bash
touch notes.md                     # create an empty file (or update its timestamp)
touch a.txt b.txt c.txt            # several at once
mkdir logs                         # create a folder
mkdir -p projects/splunk/notes     # create nested folders in one go
```

### Copy: `cp`
```bash
cp file.txt backup.txt             # copy a file
cp file.txt /tmp/                  # copy into a folder
cp -r folder/ folder_backup/       # copy a folder (recursive)
cp -i file.txt backup.txt          # ask before overwriting
cp -p file.txt backup.txt          # keep permissions and timestamps
cp -v *.log /tmp/                  # verbose: show what's copied
```

### Move / rename: `mv`
```bash
mv old.txt new.txt                 # rename
mv file.txt ~/Documents/           # move
mv *.log logs/                     # move all .log files
mv -i a.txt b.txt                  # ask before overwriting
mv -n a.txt b.txt                  # never overwrite
```

### Delete: `rm` / `rmdir`
```bash
rm file.txt                        # delete a file
rm -i *.txt                        # ask before each delete
rm -r folder/                      # delete a folder and everything in it
rm -rf folder/                     # force, no questions ⚠️
rmdir empty_folder/                # delete an empty folder only
```
> ⚠️ **There's no recycle bin.** `rm` deletes permanently. Double-check paths, especially with `-rf` and wildcards.

### Links: `ln`
```bash
ln -s /var/log/syslog ~/syslog     # symbolic link (shortcut)
ln file.txt hardlink.txt           # hard link
ls -l ~/syslog                     # shows: syslog -> /var/log/syslog
```

### File information
```bash
file mystery.bin                   # what type of file is it really?
stat notes.md                      # size, permissions, timestamps
du -h notes.md                     # disk usage of a file
```

---

## 5. Viewing Files

```bash
cat file.txt                       # print the whole file
cat -n file.txt                    # with line numbers
cat a.txt b.txt > combined.txt     # join files together
tac file.txt                       # print in reverse (last line first)

less file.txt                      # scroll through a file (best for big files)
more file.txt                      # older, simpler version of less

head file.txt                      # first 10 lines
head -n 20 file.txt                # first 20 lines
tail file.txt                      # last 10 lines
tail -n 50 file.txt                # last 50 lines
tail -f /var/log/syslog            # follow: show new lines live (Ctrl+C to stop)
tail -F app.log                    # follow, even if the file gets rotated

wc file.txt                        # lines, words, bytes
wc -l file.txt                     # just the line count
```

### `less` controls
| Key | Action |
|---|---|
| `Space` / `b` | Page down / page up |
| `g` / `G` | Top / bottom of file |
| `/word` | Search forward |
| `?word` | Search backward |
| `n` / `N` | Next / previous match |
| `F` | Follow mode (like `tail -f`) |
| `q` | Quit |

### Comparing files
```bash
diff old.conf new.conf             # show differences
diff -u old.conf new.conf          # unified format (like git diff)
cmp a.bin b.bin                    # are two files byte-identical?
```

---

## 6. Wildcards & Quoting

### Wildcards (globbing)
| Pattern | Matches | Example |
|---|---|---|
| `*` | Anything (any length) | `*.log` = all .log files |
| `?` | Exactly one character | `file?.txt` = file1.txt, fileA.txt |
| `[abc]` | One of these characters | `file[12].txt` |
| `[0-9]` | One character in a range | `log[0-9].txt` |
| `{a,b}` | Each option (brace expansion) | `cp file.{txt,bak}` |
| `{1..5}` | A sequence | `touch day{1..5}.md` |

```bash
ls *.md
rm report_202?.csv
mkdir -p project/{src,docs,tests}
echo {1..10}
```

### Quoting
| Quotes | Behaviour | Example |
|---|---|---|
| `"double"` | Variables **are** expanded | `echo "Hi $USER"` → `Hi alice` |
| `'single'` | Everything is literal | `echo 'Hi $USER'` → `Hi $USER` |
| `\` | Escape one character | `echo \$HOME` → `$HOME` |

> Always quote paths with spaces: `cd "My Documents"` or `cd My\ Documents`.

### Command substitution
Runs a command and uses its output inside another command.
```bash
echo "Today is $(date +%Y-%m-%d)"
cp app.log "app_$(date +%F).log"
files=$(ls | wc -l)
```

---

## 7. Redirection & Pipes

Every command has three data streams:

| Stream | Number | Default |
|---|---|---|
| stdin (input) | 0 | Keyboard |
| stdout (output) | 1 | Screen |
| stderr (errors) | 2 | Screen |

### Redirection
| Syntax | What it does |
|---|---|
| `cmd > file` | Send output to a file (**overwrites**) |
| `cmd >> file` | Append output to a file |
| `cmd 2> file` | Send errors to a file |
| `cmd > file 2>&1` | Send output **and** errors to the same file |
| `cmd &> file` | Same as above (Bash shortcut) |
| `cmd 2>/dev/null` | Throw errors away |
| `cmd < file` | Use a file as input |

```bash
ls -la > listing.txt
echo "new line" >> notes.md
find / -name "*.conf" 2>/dev/null        # hide "Permission denied" errors
./script.sh > output.log 2>&1
```

> `/dev/null` is a "black hole". Anything sent there disappears.

### Pipes `|`
Send one command's output into the next command.
```bash
cat access.log | grep "404"
ps aux | grep nginx
history | tail -20
ls -l | wc -l
cat access.log | cut -d' ' -f1 | sort | uniq -c | sort -rn | head
```

### `tee`: show output **and** save it
```bash
ping -c 4 8.8.8.8 | tee ping_results.txt
command | tee -a log.txt                 # append instead of overwrite
```

### Here-document: multi-line input
```bash
cat > config.txt << EOF
server=10.0.0.5
port=8080
EOF
```

### Chaining commands
| Syntax | Meaning |
|---|---|
| `cmd1 ; cmd2` | Run cmd2 after cmd1, whatever happens |
| `cmd1 && cmd2` | Run cmd2 only if cmd1 **succeeded** |
| `cmd1 \|\| cmd2` | Run cmd2 only if cmd1 **failed** |

```bash
mkdir backup && cp *.conf backup/
ping -c1 server01 || echo "server01 is down"
sudo apt update && sudo apt upgrade -y
```

---

## 8. Searching: find & grep

### `find`: search for files by name, type, size, date...
```bash
find . -name "notes.md"                   # by exact name, from current folder
find / -name "*.conf" 2>/dev/null         # whole system, hide errors
find . -iname "readme*"                   # case-insensitive name
find . -type f                            # files only
find . -type d                            # folders only
find . -type f -name "*.log" -size +100M  # .log files bigger than 100 MB
find . -size -1k                          # smaller than 1 KB
find /var/log -mtime -1                   # modified in the last 24 hours
find /tmp -mtime +7                       # modified more than 7 days ago
find . -mmin -30                          # modified in the last 30 minutes
find . -empty                             # empty files and folders
find /home -user alice                    # owned by alice
find . -perm 777                          # with exactly 777 permissions
find . -maxdepth 2 -name "*.md"           # don't go deeper than 2 levels
```

#### Doing something with each result
```bash
find . -name "*.tmp" -delete                          # delete matches ⚠️
find . -name "*.log" -exec gzip {} \;                 # run a command on each ({} = the file)
find . -name "*.sh" -exec chmod +x {} +               # + runs it once with all files (faster)
find . -name "*.txt" | xargs grep "password"          # pass results to another command
```

### `locate`: fast name search (uses a database)
```bash
locate sshd_config
sudo updatedb                             # refresh the database
```

### `grep`: search **inside** files for text
```bash
grep "error" app.log                      # lines containing "error"
grep -i "error" app.log                   # ignore case
grep -n "error" app.log                   # show line numbers
grep -v "DEBUG" app.log                   # lines NOT containing DEBUG
grep -c "error" app.log                   # count matching lines
grep -w "fail" app.log                    # whole word only (not "failed")
grep -r "password" /etc/                  # search all files in a folder
grep -rl "password" /etc/                 # just list the file names
grep -A 3 "error" app.log                 # include 3 lines After each match
grep -B 2 "error" app.log                 # 2 lines Before
grep -C 2 "error" app.log                 # 2 lines of Context either side
grep -e "error" -e "warn" app.log         # several patterns
grep -E "error|warn|fail" app.log         # extended regex (OR)
grep -o -E "[0-9]{1,3}(\.[0-9]{1,3}){3}" access.log   # print only the matched part (IPs)
grep --color=auto "error" app.log         # highlight matches
```

> `zgrep` searches inside `.gz` compressed files: `zgrep "Failed" /var/log/auth.log.2.gz`

---

## 9. Text Processing

These commands shine when combined with pipes.

### `sort`
```bash
sort names.txt                    # alphabetical
sort -r names.txt                 # reverse
sort -n numbers.txt               # numeric (so 10 comes after 9)
sort -rn numbers.txt              # numeric, biggest first
sort -u names.txt                 # sort and remove duplicates
sort -t',' -k2 data.csv           # sort by column 2, comma-separated
sort -h sizes.txt                 # human sizes (1K, 2M, 3G)
```

### `uniq`
Removes **adjacent** duplicate lines, so always `sort` first.
```bash
sort ips.txt | uniq               # unique lines
sort ips.txt | uniq -c            # count each one
sort ips.txt | uniq -c | sort -rn # most common first
sort ips.txt | uniq -d            # only lines that appear more than once
```

### `cut`: pull out columns
```bash
cut -d':' -f1 /etc/passwd         # field 1, using : as the separator (usernames)
cut -d',' -f1,3 data.csv          # fields 1 and 3
cut -c1-10 file.txt               # characters 1 to 10
```

### `tr`: translate or delete characters
```bash
echo "hello" | tr 'a-z' 'A-Z'     # HELLO
echo "a,b,c" | tr ',' '\n'        # one item per line
tr -d '\r' < windows.txt > unix.txt   # remove Windows line endings
echo "too    many   spaces" | tr -s ' '   # squeeze repeated spaces
```

### `awk`: work with columns
Splits each line into fields: `$1`, `$2`... (`$0` = the whole line, `NF` = number of fields).
```bash
awk '{print $1}' access.log                  # first column
awk '{print $1, $9}' access.log              # columns 1 and 9
awk -F':' '{print $1, $7}' /etc/passwd       # use : as the separator
awk '$9 == 404' access.log                   # lines where column 9 is 404
awk '$3 > 100 {print $1}' data.txt           # filter on a number
awk '{sum += $10} END {print sum}' access.log    # total of a column
awk 'NR==5' file.txt                         # print line 5
awk 'END {print NR}' file.txt                # count lines
awk '{print $NF}' file.txt                   # last column
```

### `sed`: find and replace / edit text
```bash
sed 's/old/new/' file.txt                 # replace the first match on each line
sed 's/old/new/g' file.txt                # replace all matches
sed 's/old/new/gI' file.txt               # all, ignore case (GNU sed)
sed -i 's/old/new/g' file.txt             # edit the file in place ⚠️
sed -i.bak 's/old/new/g' file.txt         # in place, but keep a .bak backup
sed -n '10,20p' file.txt                  # print only lines 10–20
sed '/^#/d' config.conf                   # delete comment lines
sed '/^$/d' file.txt                      # delete empty lines
sed 's/[0-9]\{4\}-[0-9]\{4\}/XXXX-XXXX/g' file.txt   # mask numbers
```
> On **macOS**, `sed -i` needs a backup extension argument: `sed -i '' 's/a/b/g' file`.

### `xargs`: turn input into arguments
```bash
cat hosts.txt | xargs -n1 ping -c1        # ping each host
find . -name "*.log" | xargs rm           # delete each found file
find . -name "*.log" -print0 | xargs -0 rm   # safe with spaces in names
```

### Other handy ones
```bash
nl file.txt                       # number the lines
paste a.txt b.txt                 # join files side by side
column -t -s',' data.csv          # display CSV as aligned columns
rev file.txt                      # reverse each line
shuf names.txt                    # shuffle lines
split -l 1000 big.log part_       # split into 1000-line files
```

### Putting it together: top 10 IPs in a web log
```bash
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10
```
```
   4210 10.0.0.15
   1980 192.168.1.20
   1150 203.0.113.7
    ...
```

---

## 10. Permissions & Ownership

### Understanding permissions
```
-rwxr-xr--
 └┬┘└┬┘└┬┘
  │  │  └── others (everyone else)
  │  └───── group
  └──────── user (owner)
```
| Letter | Number | On a file | On a folder |
|---|---|---|---|
| `r` | 4 | Read it | List its contents |
| `w` | 2 | Change it | Create/delete files inside |
| `x` | 1 | Run it | Enter it with `cd` |

Add the numbers per group: `rwx` = 4+2+1 = **7**, `r-x` = 4+1 = **5**, `r--` = **4**.

### Common permission numbers
| Number | Symbolic | Typical use |
|---|---|---|
| `755` | `rwxr-xr-x` | Scripts, programs, folders |
| `644` | `rw-r--r--` | Normal files |
| `700` | `rwx------` | Private folder |
| `600` | `rw-------` | Private files (e.g. SSH keys) |
| `777` | `rwxrwxrwx` | Everyone can do everything ⚠️ avoid |

### `chmod`: change permissions
```bash
chmod 755 script.sh               # numeric
chmod 600 ~/.ssh/id_ed25519
chmod +x script.sh                # add execute for everyone
chmod u+x script.sh               # add execute for the owner only
chmod g-w file.txt                # remove write from the group
chmod o-rwx secret.txt            # remove all access for others
chmod u=rw,g=r,o= file.txt        # set exactly
chmod -R 755 folder/              # recursive
```
`u` = user/owner, `g` = group, `o` = others, `a` = all.

### `chown` / `chgrp`: change owner or group
```bash
sudo chown alice file.txt              # change owner
sudo chown alice:developers file.txt   # owner and group
sudo chown -R www-data:www-data /var/www/   # recursive
sudo chgrp developers file.txt         # group only
```

### Special permissions
| Name | Number | Effect |
|---|---|---|
| SUID | `4000` | Program runs as the file's **owner** (e.g. `passwd` runs as root) |
| SGID | `2000` | Runs as the file's group / new files inherit the folder's group |
| Sticky bit | `1000` | In a shared folder, only the owner can delete their files (e.g. `/tmp`) |

### `umask`: default permissions for new files
```bash
umask              # e.g. 0022 → new files 644, new folders 755
```

---

## 11. Users & Groups

```bash
whoami                            # your username
id                                # your user ID, group ID and groups
groups                            # groups you belong to
who                               # who is logged in
w                                 # who is logged in and what they're doing
last                              # recent logins
su - alice                        # switch to another user
sudo command                      # run one command as root
sudo -i                           # open a root shell (careful)
sudo -l                           # what am I allowed to run with sudo?
```

### Managing users (needs sudo)
```bash
sudo adduser bob                  # create a user, interactive (Debian/Ubuntu)
sudo useradd -m -s /bin/bash bob  # create a user (all distros)
sudo passwd bob                   # set or change a password
passwd                            # change your own password
sudo usermod -aG sudo bob         # add bob to the sudo group (-a = append, important!)
sudo usermod -L bob               # lock an account
sudo usermod -U bob               # unlock
sudo userdel -r bob               # delete a user and their home folder
sudo groupadd developers          # create a group
sudo gpasswd -d bob developers    # remove bob from a group
```

### Important user files
| File | Contains |
|---|---|
| `/etc/passwd` | User accounts (no passwords) |
| `/etc/shadow` | Password hashes (root only) |
| `/etc/group` | Groups and their members |
| `/etc/sudoers` | Who can use sudo (edit **only** with `sudo visudo`) |

---

## 12. Processes & Jobs

### Viewing processes
```bash
ps                                # your processes in this terminal
ps aux                            # all processes, detailed
ps -ef                            # all processes, different format
ps aux | grep nginx               # find a specific one
ps aux --sort=-%mem | head        # biggest memory users
ps aux --sort=-%cpu | head        # biggest CPU users
pstree                            # processes as a tree
pgrep -a sshd                     # find process IDs by name
```

### `top` / `htop`: live view
```bash
top                               # q quit, M sort by memory, P sort by CPU, k kill
htop                              # friendlier version (may need installing)
```

### Stopping processes
```bash
kill 1234                         # politely ask process 1234 to stop (SIGTERM)
kill -9 1234                      # force kill (SIGKILL), last resort
pkill firefox                     # kill by name
pkill -u bob                      # kill all of bob's processes
killall nginx                     # kill all processes with that name
```

| Signal | Number | Meaning |
|---|---|---|
| SIGTERM | 15 | Please stop (default, lets the program clean up) |
| SIGKILL | 9 | Stop immediately (can't be ignored) |
| SIGHUP | 1 | Reload config (for many services) |
| SIGINT | 2 | Same as pressing Ctrl+C |

### Background jobs
```bash
long_command &                    # run in the background
jobs                              # list background jobs
fg %1                             # bring job 1 to the foreground
bg %1                             # resume a stopped job in the background
# Ctrl+Z                          # pause the current command
nohup ./script.sh &               # keep running after you log out
nohup ./script.sh > out.log 2>&1 &
disown %1                         # detach a job from the terminal
```
> For long tasks over SSH, `tmux` or `screen` let you disconnect and reconnect later without losing the session.

### Timing and repeating
```bash
time ./script.sh                  # how long did it take?
watch -n 2 'ss -tn'               # rerun a command every 2 seconds
sleep 10                          # wait 10 seconds
timeout 30 ./script.sh            # kill it if it runs longer than 30 seconds
```

---

## 13. System Information

```bash
uname -a                          # kernel and system info
cat /etc/os-release               # which Linux distro and version
hostname                          # machine name
hostnamectl                       # hostname, OS, kernel (systemd)
uptime                            # how long it's been running + load average
date                              # current date and time
timedatectl                       # time zone and clock settings
cal                               # calendar
whoami                            # current user
```

### Hardware and memory
```bash
free -h                           # RAM and swap usage
lscpu                             # CPU details
nproc                             # number of CPU cores
lsblk                             # disks and partitions
lsusb                             # USB devices
lspci                             # PCI devices (graphics, network cards)
sudo dmidecode -t system          # hardware model / serial
```

### Kernel messages
```bash
sudo dmesg | tail                 # recent kernel messages (hardware, drivers)
sudo dmesg -T | grep -i error     # with readable timestamps
```

---

## 14. Disk & Storage

```bash
df -h                             # free space on each drive
df -h /                           # just the root drive
du -sh folder/                    # total size of a folder
du -sh *                          # size of everything in the current folder
du -h --max-depth=1 / 2>/dev/null | sort -rh | head   # biggest top-level folders
ncdu /                            # interactive disk usage explorer (install first)
```

### Mounting
```bash
lsblk -f                          # disks, filesystems and mount points
sudo mount /dev/sdb1 /mnt/usb     # mount a drive
sudo umount /mnt/usb              # unmount
mount | column -t                 # show what's mounted
cat /etc/fstab                    # drives mounted at boot
```

---

## 15. Networking

### Your network settings
```bash
ip a                              # IP addresses of all interfaces (ip addr)
ip r                              # routing table / default gateway (ip route)
ip link                           # network interfaces
hostname -I                       # just your IP addresses
cat /etc/resolv.conf              # DNS servers
cat /etc/hosts                    # local hostname overrides
```
> `ifconfig` and `route` are older commands from the `net-tools` package. `ip` replaces them.

### Testing connectivity
```bash
ping google.com                   # Ctrl+C to stop
ping -c 4 8.8.8.8                 # send only 4 pings
traceroute google.com             # route packets take (may need installing)
tracepath google.com              # similar, no root needed
mtr google.com                    # live ping + traceroute
nc -zv 10.0.0.5 22                # is port 22 open on that host?
nc -zv 10.0.0.5 20-25             # scan a small range of ports
```

### DNS lookups
```bash
nslookup example.com
dig example.com
dig +short example.com            # just the IP
dig example.com MX                # mail servers
dig -x 8.8.8.8                    # reverse lookup (IP → name)
host example.com
```

### Open ports and connections: `ss`
```bash
ss -tulpn                         # listening ports and the programs using them
ss -tn                            # current TCP connections
ss -tn state established          # only established connections
sudo ss -tp                       # include process names
```
| Flag | Meaning |
|---|---|
| `-t` / `-u` | TCP / UDP |
| `-l` | Listening only |
| `-p` | Show the process |
| `-n` | Numbers, don't resolve names (faster) |

> `netstat -tulpn` is the older equivalent.

### Downloading and web requests
```bash
curl https://example.com                  # print the page
curl -I https://example.com               # only the response headers
curl -L https://example.com               # follow redirects
curl -o page.html https://example.com     # save with a name you choose
curl -O https://example.com/file.zip      # save with the original name
curl -s https://api.ipify.org             # your public IP (silent mode)
curl -X POST -d '{"a":1}' -H "Content-Type: application/json" https://api.example.com
wget https://example.com/file.zip         # download a file
wget -c https://example.com/big.iso       # resume an interrupted download
```

### Packet capture
```bash
sudo tcpdump -i eth0                      # capture on an interface
sudo tcpdump -i any port 53               # only DNS traffic
sudo tcpdump -i eth0 host 10.0.0.5        # traffic to/from one host
sudo tcpdump -i eth0 -w capture.pcap      # save to a file (open in Wireshark)
sudo tcpdump -r capture.pcap              # read a saved file
```

### Firewall
```bash
sudo ufw status verbose           # Ubuntu firewall
sudo ufw allow 22/tcp
sudo ufw deny 23
sudo ufw enable
sudo firewall-cmd --list-all      # RHEL / Fedora firewall
sudo iptables -L -n -v            # low-level rules
```

---

## 16. Remote Access: ssh, scp, rsync

### `ssh`: log into another machine
```bash
ssh alice@10.0.0.5                # connect
ssh -p 2222 alice@10.0.0.5        # non-standard port
ssh -i ~/.ssh/mykey alice@server  # use a specific key
ssh alice@server 'df -h'          # run one command and come back
exit                              # disconnect (or Ctrl+D)
```

### SSH keys
```bash
ssh-keygen -t ed25519 -C "you@example.com"   # create a key pair
ssh-copy-id alice@10.0.0.5                   # install your public key on a server
```

### `~/.ssh/config`: shortcuts for servers
```
Host web01
    HostName 10.0.0.5
    User alice
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```
Then just: `ssh web01`

### `scp`: copy files over SSH
```bash
scp file.txt alice@10.0.0.5:/tmp/            # upload
scp alice@10.0.0.5:/var/log/syslog .         # download to the current folder
scp -r folder/ alice@10.0.0.5:~/             # copy a folder
scp -P 2222 file.txt alice@server:~          # port (capital P for scp)
```

### `rsync`: smarter copying (only sends changes)
```bash
rsync -avh folder/ backup/                       # local sync
rsync -avh folder/ alice@10.0.0.5:~/folder/      # to a remote machine
rsync -avh --delete src/ dest/                   # also delete files missing from src ⚠️
rsync -avh --dry-run src/ dest/                  # show what would happen, change nothing
rsync -avhP big.iso alice@server:~/              # show progress, resumable
```
> A trailing `/` on the source matters: `src/` copies the **contents**, while `src` copies the folder itself.

---

## 17. Archives & Compression

### `tar`
```bash
tar -czvf archive.tar.gz folder/          # create a .tar.gz
tar -xzvf archive.tar.gz                  # extract
tar -xzvf archive.tar.gz -C /tmp/         # extract to a specific folder
tar -tzvf archive.tar.gz                  # list contents without extracting
tar -cjvf archive.tar.bz2 folder/         # bzip2 instead of gzip
tar -xf archive.tar.xz                    # extract (tar detects the type itself)
```
| Flag | Meaning |
|---|---|
| `c` | Create |
| `x` | Extract |
| `t` | List contents |
| `z` | gzip (`.gz`) |
| `j` | bzip2 (`.bz2`) |
| `J` | xz (`.xz`) |
| `v` | Verbose (show files) |
| `f` | File name follows (always last in the group) |

> Memory trick: **c**reate **z**ipped **f**ile = `czf`, e**x**tract **z**ipped **f**ile = `xzf`.

### gzip, zip and others
```bash
gzip file.log                     # compress → file.log.gz (removes the original)
gzip -k file.log                  # keep the original
gunzip file.log.gz                # decompress
zcat file.log.gz                  # view a .gz without extracting
zip -r archive.zip folder/        # create a .zip
unzip archive.zip                 # extract
unzip -l archive.zip              # list contents
unzip archive.zip -d /tmp/out     # extract into a folder
```

---

## 18. Package Management

### Debian / Ubuntu / Kali (`apt`)
```bash
sudo apt update                   # refresh the package list
sudo apt upgrade                  # upgrade installed packages
sudo apt install nmap             # install
sudo apt remove nmap              # uninstall
sudo apt purge nmap               # uninstall + delete config files
sudo apt autoremove               # remove unused dependencies
apt search wireshark              # search
apt show nmap                     # package details
apt list --installed              # list installed packages
sudo dpkg -i package.deb          # install a downloaded .deb file
```

### RHEL / Fedora / CentOS / Rocky (`dnf`, older `yum`)
```bash
sudo dnf check-update
sudo dnf upgrade
sudo dnf install nmap
sudo dnf remove nmap
dnf search wireshark
dnf list installed
sudo rpm -i package.rpm
```

### Others
| Distro | Install command |
|---|---|
| Arch | `sudo pacman -S nmap` |
| openSUSE | `sudo zypper install nmap` |
| Alpine | `sudo apk add nmap` |
| macOS (Homebrew) | `brew install nmap` |
| Universal | `sudo snap install <name>` / `flatpak install <name>` |

---

## 19. Services & Logs (systemd)

### `systemctl`: manage services
```bash
systemctl status ssh              # is it running? recent logs
sudo systemctl start ssh
sudo systemctl stop ssh
sudo systemctl restart ssh
sudo systemctl reload ssh         # reload config without a full restart
sudo systemctl enable ssh         # start automatically at boot
sudo systemctl disable ssh        # don't start at boot
sudo systemctl enable --now ssh   # enable and start in one go
systemctl is-active ssh
systemctl list-units --type=service --state=running
systemctl --failed                # services that failed
```
> The SSH service is called `ssh` on Debian/Ubuntu and `sshd` on RHEL/Fedora.

### `journalctl`: read systemd logs
```bash
journalctl                        # all logs (oldest first)
journalctl -r                     # newest first
journalctl -f                     # follow live
journalctl -u ssh                 # logs for one service
journalctl -u ssh --since "1 hour ago"
journalctl --since "2026-12-13 09:00" --until "2026-12-13 12:00"
journalctl -p err                 # errors and worse
journalctl -b                     # since the last boot
journalctl -n 50                  # last 50 lines
journalctl --disk-usage
```

### Classic log files in `/var/log`
| File | Contains |
|---|---|
| `/var/log/syslog` (Debian/Ubuntu) | General system log |
| `/var/log/messages` (RHEL) | General system log |
| `/var/log/auth.log` (Debian/Ubuntu) | Logins, sudo, SSH |
| `/var/log/secure` (RHEL) | Logins, sudo, SSH |
| `/var/log/kern.log` | Kernel messages |
| `/var/log/apache2/` or `/var/log/httpd/` | Apache web server |
| `/var/log/nginx/` | Nginx web server |
| `/var/log/dpkg.log` | Package installs (Debian/Ubuntu) |

```bash
sudo tail -f /var/log/auth.log
sudo grep "Failed password" /var/log/auth.log
```

---

## 20. Scheduling Tasks (cron)

```bash
crontab -e                        # edit your scheduled jobs
crontab -l                        # list them
crontab -r                        # remove all of them ⚠️
sudo crontab -u bob -l            # another user's jobs
```

### Cron format
```
┌───────── minute (0-59)
│ ┌─────── hour (0-23)
│ │ ┌───── day of month (1-31)
│ │ │ ┌─── month (1-12)
│ │ │ │ ┌─ day of week (0-7, 0 and 7 = Sunday)
│ │ │ │ │
* * * * *  command
```

| Schedule | Meaning |
|---|---|
| `*/5 * * * *` | Every 5 minutes |
| `0 * * * *` | Every hour, on the hour |
| `30 2 * * *` | Every day at 2:30 am |
| `0 9 * * 1-5` | 9 am, Monday to Friday |
| `0 0 1 * *` | Midnight on the 1st of every month |
| `@reboot` | Once at startup |

```cron
30 2 * * * /home/alice/backup.sh >> /home/alice/backup.log 2>&1
```
> Use **full paths** in cron jobs. Cron doesn't load your normal environment. [crontab.guru](https://crontab.guru) checks your schedule.

Other places cron jobs live: `/etc/crontab`, `/etc/cron.d/`, `/etc/cron.daily/`, `/etc/cron.hourly/`.

### `at`: run something once, later
```bash
echo "/home/alice/report.sh" | at 17:00
atq                               # list pending jobs
atrm 3                            # remove job 3
```

---

## 21. Environment Variables & Shell Config

```bash
echo $HOME                        # print a variable
echo $PATH                        # folders searched for commands
echo $USER $SHELL $PWD
env                               # all environment variables
printenv PATH

MYVAR="hello"                     # set (this shell only, no spaces around =)
export MYVAR="hello"              # set and pass to programs you run
unset MYVAR                       # remove
export PATH="$PATH:$HOME/bin"     # add a folder to PATH
```

### Config files
| File | Loaded when |
|---|---|
| `~/.bashrc` | Every new interactive terminal |
| `~/.bash_profile` / `~/.profile` | Login shells |
| `/etc/bash.bashrc`, `/etc/profile` | System-wide versions |

```bash
nano ~/.bashrc                    # edit it
source ~/.bashrc                  # reload without opening a new terminal
```

### Aliases: your own shortcuts
```bash
alias ll='ls -lah'
alias gs='git status'
alias ..='cd ..'
alias update='sudo apt update && sudo apt upgrade -y'
alias                             # list all aliases
unalias ll                        # remove one
```
Put aliases in `~/.bashrc` to keep them permanently.

### Text editors in the terminal
| Editor | Open | Save | Quit |
|---|---|---|---|
| `nano` | `nano file` | `Ctrl+O`, Enter | `Ctrl+X` |
| `vim` | `vim file` | `Esc` then `:w` | `Esc` then `:q` (`:wq` save+quit, `:q!` quit without saving) |

> In `vim`, press `i` to start typing and `Esc` to stop.

---

## 22. History & Keyboard Shortcuts

### History
```bash
history                           # past commands, numbered
history | grep ssh                # search history
!42                               # rerun command number 42
!!                                # rerun the last command
sudo !!                           # rerun the last command with sudo (very handy)
!$                                # last argument of the previous command
!ssh                              # rerun the most recent command starting with "ssh"
history -c                        # clear this session's history
```

### Keyboard shortcuts
| Shortcut | Action |
|---|---|
| `Tab` | Autocomplete file/command names (press twice for options) |
| `↑` / `↓` | Previous / next command |
| `Ctrl+R` | Search history as you type (press again for older matches) |
| `Ctrl+C` | Cancel the running command |
| `Ctrl+Z` | Pause the running command (`fg` to resume) |
| `Ctrl+D` | Exit the shell / end of input |
| `Ctrl+L` | Clear the screen (same as `clear`) |
| `Ctrl+A` / `Ctrl+E` | Jump to start / end of the line |
| `Ctrl+U` | Delete from cursor to the start of the line |
| `Ctrl+K` | Delete from cursor to the end of the line |
| `Ctrl+W` | Delete the previous word |
| `Alt+B` / `Alt+F` | Move back / forward one word |
| `Alt+.` | Insert the last argument of the previous command |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Copy / paste in most Linux terminals |

---

## 23. Bash Scripting Basics

### A first script
```bash
#!/usr/bin/env bash
# backup.sh - copy logs into a dated folder

set -euo pipefail      # stop on errors, unset variables and failed pipes

dest="$HOME/backups/$(date +%F)"
mkdir -p "$dest"
cp /var/log/*.log "$dest/"
echo "Backup saved to $dest"
```
Run it:
```bash
chmod +x backup.sh
./backup.sh
# or: bash backup.sh
```

### Variables
```bash
name="alice"                      # no spaces around =
echo "Hello $name"
echo "Hello ${name}!"             # braces make the edge clear
today=$(date +%F)                 # store command output
count=$((5 + 3))                  # arithmetic
readonly PI=3.14                  # can't be changed
```

### Script arguments
| Variable | Meaning |
|---|---|
| `$0` | Script name |
| `$1`, `$2`... | First, second... argument |
| `$#` | Number of arguments |
| `$@` | All arguments (use as `"$@"`) |
| `$?` | Exit code of the last command (0 = success) |
| `$$` | This script's process ID |

```bash
#!/usr/bin/env bash
echo "Checking host: $1"
ping -c1 "$1" > /dev/null && echo "UP" || echo "DOWN"
```
```bash
./check.sh 8.8.8.8
```

### User input
```bash
read -p "Enter a username: " user
read -sp "Password: " pass        # -s hides what's typed
echo
```

### If statements
```bash
if [[ -f "/etc/passwd" ]]; then
    echo "File exists"
elif [[ -d "/etc" ]]; then
    echo "It's a folder"
else
    echo "Not found"
fi
```

#### Common tests
| Test | True when |
|---|---|
| `-f file` | File exists |
| `-d dir` | Folder exists |
| `-e path` | Anything exists at that path |
| `-r` / `-w` / `-x file` | Readable / writable / executable |
| `-s file` | File exists and isn't empty |
| `-z "$var"` | Variable is empty |
| `-n "$var"` | Variable is not empty |
| `"$a" == "$b"` | Strings are equal |
| `"$a" != "$b"` | Strings differ |
| `$a -eq $b` | Numbers equal |
| `-ne`, `-lt`, `-le`, `-gt`, `-ge` | Not equal, <, <=, >, >= |
| `&&` / `\|\|` inside `[[ ]]` | AND / OR |

### Loops
```bash
# For each item in a list
for host in web01 web02 db01; do
    echo "Pinging $host"
    ping -c1 "$host" > /dev/null && echo "  up" || echo "  down"
done

# Numbers
for i in {1..5}; do
    echo "Count $i"
done

# Each file
for f in *.log; do
    echo "$f has $(wc -l < "$f") lines"
done

# Each line of a file
while read -r line; do
    echo "IP: $line"
done < ips.txt

# Repeat while a condition is true
count=1
while [[ $count -le 3 ]]; do
    echo "Attempt $count"
    ((count++))
done
```

### Case statements
```bash
case "$1" in
    start)   echo "Starting..." ;;
    stop)    echo "Stopping..." ;;
    *)       echo "Usage: $0 {start|stop}" ;;
esac
```

### Functions
```bash
check_port() {
    local host=$1
    local port=$2
    if nc -z -w2 "$host" "$port" 2>/dev/null; then
        echo "$host:$port open"
    else
        echo "$host:$port closed"
    fi
}

check_port 10.0.0.5 22
check_port 10.0.0.5 443
```

### Arrays
```bash
servers=("web01" "web02" "db01")
echo "${servers[0]}"              # first item
echo "${servers[@]}"              # all items
echo "${#servers[@]}"             # how many
for s in "${servers[@]}"; do echo "$s"; done
```

### Exit codes
```bash
exit 0                            # success
exit 1                            # failure
ls /nope; echo $?                 # prints a non-zero number because ls failed
```

### Scripting tips
- Always **quote variables**: `"$var"` (stops breakage on spaces).
- Use `[[ ]]` rather than `[ ]` in Bash. It's safer.
- Check a script for problems with `shellcheck script.sh`.
- Debug by running `bash -x script.sh`, which prints each command as it runs.

---

## 24. Security & SOC-Useful Commands

### Who's been logging in?
```bash
last                                         # successful logins
sudo lastb                                   # failed logins
lastlog                                      # last login for every user
who                                          # logged in now
w                                            # logged in now + what they're running
```

### Investigating authentication logs
```bash
# Failed SSH logins (Debian/Ubuntu: auth.log, RHEL: secure)
sudo grep "Failed password" /var/log/auth.log

# Top IPs with failed SSH passwords
sudo grep "Failed password" /var/log/auth.log \
  | grep -oE "from [0-9.]+" | awk '{print $2}' \
  | sort | uniq -c | sort -rn | head

# Successful logins
sudo grep "Accepted" /var/log/auth.log

# sudo usage
sudo grep "sudo:" /var/log/auth.log

# Same with journalctl
journalctl -u ssh --since today | grep -i "failed"
```

### What's running and listening?
```bash
sudo ss -tulpn                               # listening ports + programs
sudo ss -tnp state established               # live connections + programs
ps auxf                                      # process tree
sudo lsof -i                                 # open network connections
sudo lsof -i :443                            # what's using port 443
sudo lsof -p 1234                            # files a process has open
ls -l /proc/1234/exe                         # the actual program behind PID 1234
cat /proc/1234/cmdline | tr '\0' ' '         # full command line of a process
```

### Persistence checks (places attackers hide things)
```bash
crontab -l                                   # your cron jobs
sudo ls -la /etc/cron*                       # system cron folders
cat /etc/crontab
systemctl list-unit-files --state=enabled    # services that start at boot
ls -la ~/.ssh/                               # check authorized_keys for unknown keys
cat ~/.ssh/authorized_keys
cat ~/.bashrc                                # look for odd commands or aliases
awk -F: '$3 == 0 {print $1}' /etc/passwd     # accounts with UID 0 (should only be root)
awk -F: '$7 !~ /nologin|false/ {print $1, $7}' /etc/passwd   # accounts that can log in
```

### Suspicious files
```bash
sudo find / -perm -4000 -type f 2>/dev/null          # SUID programs
find / -perm -o+w -type f 2>/dev/null                 # world-writable files
sudo find / -mtime -1 -type f 2>/dev/null | grep -v "^/proc\|^/sys"   # changed in last 24h
find /tmp /var/tmp /dev/shm -type f                   # common hiding spots
ls -la /tmp
```

### Examining a file
```bash
file suspicious.bin                          # real file type
strings suspicious.bin | less                # readable text inside a binary
strings suspicious.bin | grep -iE "http|\.com|/bin/sh"
xxd suspicious.bin | head                    # hex view
sha256sum suspicious.bin                     # hash (search it on VirusTotal)
md5sum suspicious.bin
```

### Encoding and decoding
```bash
echo "aGVsbG8=" | base64 -d                  # decode Base64 → hello
echo -n "hello" | base64                     # encode
echo "68656c6c6f" | xxd -r -p                # decode hex → hello
```

### Quick network checks
```bash
dig +short suspicious-domain.com
whois 203.0.113.7                            # who owns an IP or domain
curl -s ipinfo.io/203.0.113.7                # IP location/owner info
cat /etc/hosts                               # check for tampering
```

### Checking file integrity
```bash
sha256sum file.iso                           # compare with the publisher's hash
sha256sum -c checksums.txt                   # check many files at once
```

---

## 25. Dangerous Commands to Be Careful With

| Command | Why it's dangerous |
|---|---|
| `rm -rf /` or `rm -rf ~` | Deletes everything (system or your home folder) |
| `rm -rf *` in the wrong folder | Deletes everything in the current folder |
| `rm -rf $VAR/` with an empty `$VAR` | Becomes `rm -rf /` |
| `chmod -R 777 /` | Breaks system security completely |
| `dd if=... of=/dev/sda` | Overwrites a whole disk |
| `mkfs.ext4 /dev/sda` | Formats a disk |
| `> important.txt` | Instantly empties the file |
| `:(){ :\|:& };:` | "Fork bomb", crashes the system |
| `curl ... \| bash` | Runs a script from the internet without seeing it first |
| `sudo` in front of anything you don't understand | Root can break anything |

> **Habits that save you:** run `pwd` before deleting, use `ls` with the same wildcard before `rm`, use `-i` for confirmation, and use `--dry-run` where it's available.

---

## 26. Quick Reference Table

| Command | Purpose |
|---|---|
| `pwd` | Show current folder |
| `cd` | Change folder |
| `ls -la` | List all files, detailed |
| `mkdir -p` | Create folders |
| `touch` | Create empty file |
| `cp -r` | Copy |
| `mv` | Move / rename |
| `rm -r` | Delete |
| `cat` / `less` | View files |
| `head` / `tail -f` | Start / end / follow a file |
| `find` | Search for files |
| `grep` | Search text inside files |
| `sort` / `uniq -c` | Sort / count duplicates |
| `cut` / `awk` | Extract columns |
| `sed` | Find and replace |
| `wc -l` | Count lines |
| `chmod` / `chown` | Permissions / owner |
| `sudo` | Run as root |
| `ps aux` / `top` | View processes |
| `kill` / `pkill` | Stop processes |
| `df -h` / `du -sh` | Disk space |
| `free -h` | Memory |
| `ip a` | IP addresses |
| `ping` / `traceroute` | Test connectivity |
| `dig` / `nslookup` | DNS lookups |
| `ss -tulpn` | Listening ports |
| `curl` / `wget` | Web requests / downloads |
| `ssh` / `scp` / `rsync` | Remote access / copying |
| `tar -czvf` / `tar -xzvf` | Create / extract archives |
| `apt` / `dnf` | Install software |
| `systemctl` | Manage services |
| `journalctl` | Read logs |
| `crontab -e` | Schedule tasks |
| `history` / `Ctrl+R` | Past commands |
| `man` / `--help` | Get help |

---

## Resources

- [explainshell.com](https://explainshell.com): paste any command and see what each part does
- [tldr pages](https://tldr.sh): short practical examples for commands
- [crontab.guru](https://crontab.guru): check cron schedules
- [ShellCheck](https://www.shellcheck.net): find bugs in Bash scripts
- [The Linux Command Line (free book)](https://linuxcommand.org/tlcl.php)
- [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/): learn Linux commands through a game
