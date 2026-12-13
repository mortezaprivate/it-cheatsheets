# The `regex` Command in SPL

[← Back to the SPL cheat sheet](../spl-cheatsheet.md)

## What it does

`regex` is a **filter**. It keeps only the events where a field matches a regular expression (a text pattern), or with `!=`, removes them.

It does **not** create new fields. It only decides which events stay.

## Syntax

```spl
| regex field="pattern"      ``` keep events that match ```
| regex field!="pattern"     ``` remove events that match ```
| regex "pattern"            ``` no field given = searches _raw (the whole event) ```
```

---

## Example

Sample web events:

| _time | clientip | uri |
|---|---|---|
| 10:01 | 10.0.0.5 | /index.html |
| 10:02 | 10.0.0.8 | /login.php |
| 10:03 | 203.0.113.7 | /admin/config.php |
| 10:04 | 10.0.0.5 | /images/logo.png |
| 10:05 | 198.51.100.2 | /shell.asp |

### Keep only script pages (.php or .asp)

```spl
index=web | regex uri="\.(php|asp)$"
```

| _time | clientip | uri |
|---|---|---|
| 10:02 | 10.0.0.8 | /login.php |
| 10:03 | 203.0.113.7 | /admin/config.php |
| 10:05 | 198.51.100.2 | /shell.asp |

`\.(php|asp)$` means: a literal dot, then `php` or `asp`, at the very end.

### Remove internal 10.x.x.x addresses (keep external IPs)

```spl
index=web | regex clientip!="^10\."
```

| _time | clientip | uri |
|---|---|---|
| 10:03 | 203.0.113.7 | /admin/config.php |
| 10:05 | 198.51.100.2 | /shell.asp |

`^10\.` means: starts with `10.`

---

## Regex basics

| Pattern | Meaning | Example |
|---|---|---|
| `.` | Any single character | `a.c` matches `abc` |
| `\.` | A literal dot | `\.com` |
| `\d` | A digit (0–9) | `\d\d\d` matches `404` |
| `\w` | Letter, digit or underscore | `\w+` matches `admin_1` |
| `\s` | Whitespace | |
| `+` | One or more of the previous thing | `\d+` matches `12345` |
| `*` | Zero or more | |
| `?` | Optional (zero or one) | `https?` matches `http` and `https` |
| `{n}` | Exactly n times | `\d{4}` matches `2026` |
| `{n,}` | n or more times | `[a-z]{20,}` |
| `^` / `$` | Start / end of the value | `^admin` |
| `(a\|b)` | a or b | `(php\|asp)` |
| `[abc]` | Any one of these characters | `[0-9a-f]` |
| `(?i)` | Ignore case (put it at the start) | `(?i)error` matches `ERROR` |

> `regex` is **case-sensitive** by default. `"error"` won't match `"ERROR"` unless you add `(?i)`.

---

## SOC-style examples

PowerShell launched with encoded commands (often suspicious):
```spl
index=proc process_name="powershell.exe"
| regex command_line="(?i)-(enc|encodedcommand)\s"
```

Usernames that look like service accounts:
```spl
index=auth | regex user="^svc_"
```

Domains with long random-looking names (possible DGA malware):
```spl
index=dns | regex query="^[a-z0-9]{20,}\."
```

Events containing something shaped like an IP address:
```spl
index=app | regex _raw="\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}"
```

---

## `regex` vs `rex` vs `match()`

| Command | What it does | Example |
|---|---|---|
| `regex` | **Filters** events by a pattern | `\| regex uri="\.php$"` |
| `rex` | **Extracts** part of the text into a new field | `\| rex "user=(?<user>\w+)"` |
| `match()` | A **function** returning true/false, used in `where` or `eval` | `\| where match(uri, "\.php$")` |

**Remember:** `regex` keeps or drops events. `rex` pulls data out of them.

---

## Tips

- If a plain search works, use it instead. `index=web uri="*.php"` is faster than `regex`, because a search filters while the data is read, while `regex` only runs on events already found. Save `regex` for patterns a wildcard can't express.
- Test patterns on [regex101.com](https://regex101.com) first, with the **PCRE** option (the flavour Splunk uses).

---

## Try it yourself (no real data needed)

Paste this into the Splunk search bar:

```spl
| makeresults count=5
| streamstats count AS n
| eval uri=case(n=1,"/index.html", n=2,"/login.php", n=3,"/admin/config.php", n=4,"/images/logo.png", n=5,"/shell.asp")
| regex uri="\.(php|asp)$"
| table uri
```

**What each line does:**

| Line | Purpose |
|---|---|
| `makeresults count=5` | Creates 5 empty fake events |
| `streamstats count AS n` | Numbers them 1 to 5 |
| `eval uri=case(...)` | Gives each event a different URI |
| `regex uri="\.(php\|asp)$"` | Keeps only URIs ending in `.php` or `.asp` |
| `table uri` | Shows just the `uri` column |

**Expected output:**

| uri |
|---|
| /login.php |
| /admin/config.php |
| /shell.asp |

Change the regex line to `| regex uri!="\.(php|asp)$"` to get the other two instead (`/index.html` and `/images/logo.png`).
