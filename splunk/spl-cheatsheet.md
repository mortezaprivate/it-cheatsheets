# Splunk SPL Cheat Sheet

A personal reference of useful Splunk **Search Processing Language (SPL)** commands, with explanations and example usage.

> **Tip:** Add new commands under the matching section, using the same layout: a short description, the syntax, and one or more examples.

---

## Table of Contents

1. [SPL Basics](#1-spl-basics)
2. [Time Modifiers](#2-time-modifiers)
3. [Filtering Results](#3-filtering-results)
4. [Shaping Output](#4-shaping-output)
5. [Statistics & Aggregation](#5-statistics--aggregation)
6. [Charts & Time Series](#6-charts--time-series)
7. [The `eval` Command & Functions](#7-the-eval-command--functions)
8. [Field Extraction](#8-field-extraction)
9. [Multivalue Fields](#9-multivalue-fields)
10. [Combining Searches](#10-combining-searches)
11. [Lookups](#11-lookups)
12. [Advanced Statistics](#12-advanced-statistics)
13. [Metadata & Fast Searches](#13-metadata--fast-searches)
14. [Geo & IP Commands](#14-geo--ip-commands)
15. [Testing & Utility Commands](#15-testing--utility-commands)
16. [Common Use-Case Searches](#16-common-use-case-searches)
17. [Performance Tips](#17-performance-tips)
18. [Quick Reference Table](#18-quick-reference-table)

---

## 1. SPL Basics

### How a search is built
An SPL search runs left to right. The first part pulls events from the indexes, and each pipe (`|`) passes those results to the next command.

```spl
index=web sourcetype=access_combined status=500
| stats count by host
| sort - count
```

### Boolean operators
`AND`, `OR` and `NOT` **must be uppercase**. `AND` is implied between terms.

```spl
index=security (action=failure OR action=blocked) NOT user=svc_*
```

### Wildcards and quotes
```spl
index=web uri="/api/*"          ``` wildcard ```
index=web "connection refused"  ``` exact phrase ```
```

### `!=` vs `NOT`
| Syntax | Returns |
|---|---|
| `status!=200` | Events where `status` **exists** and isn't 200 |
| `NOT status=200` | Same as above **plus** events with no `status` field at all |

[Full explanation with example output](explanations/not-equal-vs-not.md)
### Comparison operators
`=`, `!=`, `<`, `<=`, `>`, `>=`

```spl
index=web bytes>10000 response_time<=2
```

### Comments
Use triple backticks inside a search to add comments:
```spl
index=web ``` only production web logs ``` env=prod
```

### Default fields
| Field | Meaning |
|---|---|
| `_time` | Event timestamp |
| `_raw` | Original raw event text |
| `host` | Host the data came from |
| `source` | File path or input the data came from |
| `sourcetype` | Data format type |
| `index` | Index the event is stored in |

---

## 2. Time Modifiers

Set time ranges inside the search itself (these override the time picker).

| Modifier | Meaning |
|---|---|
| `earliest=-24h` | Starting 24 hours ago |
| `latest=now` | Up to now |
| `earliest=-7d@d` | 7 days ago, snapped to midnight |
| `earliest=@w1` | Start of this week (Monday) |
| `earliest=-1mon@mon latest=@mon` | All of last month |
| `earliest="12/01/2026:00:00:00"` | Absolute time (`%m/%d/%Y:%H:%M:%S`) |

Units: `s` seconds, `m` minutes, `h` hours, `d` days, `w` weeks, `mon` months, `y` years. The `@` snaps the time down to the start of that unit.

```spl
index=web earliest=-1d@d latest=@d
``` all of yesterday ```
```

---

## 3. Filtering Results

### `search`
Filters results further down the pipeline (same syntax as the start of a search).
```spl
index=web | stats count by status | search count>100
```

### `where`
Filters using an `eval`-style expression. Better for comparing two fields or using functions.
```spl
index=web | where bytes_out > bytes_in
index=web | where like(uri, "%login%")
index=web | where match(user, "^admin")
index=net | where cidrmatch("10.0.0.0/8", src_ip)
index=web | where isnull(user)
```
> Note: in `where`, string values need **double quotes**. Unquoted words are treated as field names.

### `regex`
Keeps (or removes, with `!=`) results that match a regular expression.
```spl
index=web | regex uri="\.(php|asp)$"
index=web | regex user!="^svc_"
```
[Full explanation with example output](explanations/regex-command.md)

### `dedup`
Removes duplicate results, keeping the first one seen.
```spl
index=web | dedup user
index=web | dedup host, source
index=web | dedup user sortby -_time    ``` keep the most recent per user ```
```

### `head` / `tail`
Returns the first or last N results (default 10).
```spl
index=web | head 20
index=web | tail 5
```

---

## 4. Shaping Output

### `table`
Shows only the listed fields, in that order, as a table.
```spl
index=web | table _time, host, clientip, status, uri
```

### `fields`
Keeps (`+`) or removes (`-`) fields. Faster than `table` mid-search because it cuts down the data passed along.
```spl
index=web | fields host, status, uri
index=web | fields - _raw, punct
```

### `rename`
Renames fields. Use quotes for names with spaces; wildcards are supported.
```spl
| rename clientip AS "Client IP", count AS Total
| rename src_* AS source_*
```

### `sort`
Sorts results. `-` is descending, `+` (or nothing) is ascending. By default `sort` returns at most 10,000 results; `sort 0` removes the limit.
```spl
| sort - count
| sort host, -_time
| sort 0 -bytes
```

### `reverse`
Reverses the order of the results.
```spl
index=web | head 100 | reverse
```

### `fillnull`
Replaces empty/null values (default value is `0`).
```spl
| fillnull value=0 errors
| fillnull value="N/A" user department
```

### `addtotals` / `addcoltotals`
Adds a row total column or a totals row at the bottom.
```spl
| chart count over host by status | addtotals fieldname=Total
| stats sum(bytes) as bytes by host | addcoltotals labelfield=host label="ALL HOSTS"
```

### `convert`
Converts field values, commonly timestamps into readable form.
```spl
| convert ctime(_time) AS readable_time
| convert timeformat="%Y-%m-%d" ctime(last_seen)
```

---

## 5. Statistics & Aggregation

### `stats`
The most-used SPL command. Calculates statistics, optionally grouped with `by`.

```spl
index=web | stats count
index=web | stats count by status
index=web | stats count, avg(response_time) AS avg_rt, max(bytes) by host
index=web | stats dc(clientip) AS unique_visitors by uri
index=auth | stats values(src_ip) AS ips, count by user
index=web | stats earliest(_time) AS first_seen, latest(_time) AS last_seen by clientip
```

#### Common `stats` functions
| Function | Description |
|---|---|
| `count` / `count(field)` | Number of events / events where field exists |
| `dc(field)` | Distinct count |
| `sum(field)` | Total |
| `avg(field)` | Average |
| `min(field)` / `max(field)` | Minimum / maximum |
| `median(field)` | Median |
| `mode(field)` | Most common value |
| `stdev(field)` | Standard deviation |
| `range(field)` | max − min |
| `perc95(field)` | 95th percentile (any number works, e.g. `perc99`) |
| `values(field)` | Unique values (sorted) |
| `list(field)` | All values, in order, including duplicates |
| `first(field)` / `last(field)` | First / last value seen |
| `earliest(field)` / `latest(field)` | Value from the earliest / latest event in time |

### `top`
Most common values of a field, with count and percentage.
```spl
index=web | top limit=10 clientip
index=web | top uri by host showperc=false
```

### `rare`
Least common values of a field (the opposite of `top`).
```spl
index=proc | rare limit=20 process_name
```

### `eventstats`
Like `stats`, but **adds** the result to every event instead of replacing them. Useful for comparing each event to an overall value.
```spl
index=web
| eventstats avg(response_time) AS avg_rt by host
| where response_time > avg_rt * 2
```

### `streamstats`
Calculates running (cumulative) statistics in event order.
```spl
index=web | streamstats count AS event_number
index=web | sort _time | streamstats sum(bytes) AS running_total
index=web | streamstats window=5 avg(response_time) AS moving_avg by host
```

---

## 6. Charts & Time Series

### `timechart`
Statistics over time. `_time` is always the x-axis.
```spl
index=web | timechart span=1h count
index=web | timechart span=15m count by status
index=web | timechart span=1d avg(response_time) by host limit=5 useother=false
```
- `span=` sets the bucket size.
- `limit=` sets the max number of series (default 10); the rest go into `OTHER`.
- `useother=false` removes the `OTHER` series. `usenull=false` removes `NULL`.

### `chart`
Statistics in a table using any field as the x-axis.
```spl
index=web | chart count over host by status
index=web | chart avg(bytes) by uri
```

### `bin` (alias `bucket`)
Groups numeric or time values into buckets. Pair it with `stats` for more control than `timechart`.
```spl
index=web | bin _time span=5m | stats count by _time, host
index=web | bin bytes span=1000 | stats count by bytes
```

### `trendline`
Adds a moving average. `sma` = simple, `ema` = exponential, `wma` = weighted.
```spl
index=web | timechart span=1h count | trendline sma5(count) AS trend
```

### `predict`
Forecasts future values of a time series.
```spl
index=web | timechart span=1d count | predict count future_timespan=7
```

### `xyseries` / `untable`
Turns a "long" table into a "wide" one (`xyseries`) and back (`untable`).
```spl
| stats count by host, status | xyseries host status count
| untable host status count
```

### `delta` / `accum`
`delta` = difference from the previous result. `accum` = running total.
```spl
| timechart span=1h count | delta count AS change
| timechart span=1h count | accum count AS cumulative
```

---

## 7. The `eval` Command & Functions

`eval` creates a new field or overwrites an existing one using an expression.

```spl
| eval kb = bytes / 1024
| eval full_name = first . " " . last          ``` . joins strings ```
| eval is_error = if(status >= 500, "yes", "no")
| eval a=1, b=2, c=a+b                          ``` several at once ```
```

### Conditional functions
```spl
| eval severity = case(
    status >= 500, "critical",
    status >= 400, "warning",
    true(), "ok")
| eval user = coalesce(user, username, "unknown")    ``` first non-null value ```
| eval result = if(isnull(error), "success", "fail")
| eval flag = if(like(uri, "%admin%"), 1, 0)
| eval valid = if(match(email, "^[^@]+@[^@]+\.[a-z]+$"), "yes", "no")
| eval x = nullif(a, b)                              ``` null if a == b ```
| eval cat = if(in(status, "401","403"), "denied", "other")
```

### Text functions
| Function | Example | Result |
|---|---|---|
| `lower(x)` / `upper(x)` | `lower("ABC")` | `abc` |
| `len(x)` | `len("splunk")` | `6` |
| `substr(x, start, length)` | `substr("splunk", 1, 3)` | `spl` (starts at 1) |
| `replace(x, regex, new)` | `replace(phone, "-", "")` | Removes dashes |
| `trim(x)` / `ltrim` / `rtrim` | `trim("  hi ")` | `hi` |
| `split(x, delim)` | `split("a,b,c", ",")` | Multivalue `a`,`b`,`c` |
| `urldecode(x)` | `urldecode("a%20b")` | `a b` |
| `md5(x)` / `sha256(x)` | `sha256(user)` | Hash string |

### Number functions
```spl
| eval r = round(avg_rt, 2)
| eval a = abs(diff)
| eval c = ceiling(x), f = floor(x)
| eval p = pow(2, 10), s = sqrt(16)
| eval pct = round((errors / total) * 100, 1)
| eval n = tonumber(string_value)
| eval s = tostring(bytes, "commas")       ``` 1234567 -> 1,234,567 ```
| eval d = tostring(seconds, "duration")   ``` 3725 -> 01:02:05 ```
```

### Time functions
```spl
| eval now_time = now()
| eval readable = strftime(_time, "%Y-%m-%d %H:%M:%S")
| eval epoch = strptime(date_string, "%d/%m/%Y %H:%M")
| eval yesterday = relative_time(now(), "-1d@d")
| eval hour = strftime(_time, "%H"), weekday = strftime(_time, "%A")
| eval age_days = round((now() - _time) / 86400, 1)
```
Common format codes: `%Y` year, `%m` month, `%d` day, `%H` hour (24h), `%M` minute, `%S` second, `%A` weekday name, `%b` month name, `%z` time zone offset.

### Type-checking functions
`isnull(x)`, `isnotnull(x)`, `isnum(x)`, `isstr(x)`, `typeof(x)`

---

## 8. Field Extraction

### `rex`
Extracts fields with regex named groups `(?<fieldname>...)`.
```spl
index=app | rex "user=(?<user>\w+)"
index=app | rex field=message "error code (?<err_code>\d+)"
index=mail | rex field=from "@(?<domain>[\w.-]+)$"
index=app | rex max_match=0 "ip=(?<ip>\d+\.\d+\.\d+\.\d+)"   ``` capture all matches ```
```

`rex mode=sed` replaces text (useful for masking data):
```spl
index=app | rex mode=sed field=_raw "s/\d{4}-\d{4}-\d{4}-(\d{4})/XXXX-XXXX-XXXX-\1/g"
```

### `spath`
Extracts fields from JSON or XML.
```spl
index=api sourcetype=_json | spath
index=api | spath input=payload path=user.id output=user_id
index=api | spath path=items{}.name output=item_names    ``` {} = array ```
```

### `extract` (alias `kv`)
Extracts `key=value` pairs automatically.
```spl
index=app | extract pairdelim=",", kvdelim="="
```

### `erex`
Generates a regex from example values (handy for learning; check the regex it produces).
```spl
index=app | erex user examples="alice,bob"
```

---

## 9. Multivalue Fields

A multivalue field holds more than one value in a single event.

### `makemv`
Splits one value into several.
```spl
| makemv delim="," recipients
```

### `mvexpand`
Turns each value of a multivalue field into its own row.
```spl
| makemv delim="," recipients | mvexpand recipients | stats count by recipients
```

### `mvcombine`
The opposite of `mvexpand`: merges rows that differ only in one field.
```spl
| stats count by host, user | fields host user | mvcombine user
```

### Multivalue `eval` functions
```spl
| eval num = mvcount(recipients)               ``` number of values ```
| eval first = mvindex(recipients, 0)          ``` 0-based index ```
| eval last = mvindex(recipients, -1)
| eval joined = mvjoin(recipients, "; ")
| eval internal = mvfilter(match(recipients, "@company\.com$"))
| eval uniq = mvdedup(recipients)
| eval has_admin = if(isnotnull(mvfind(users, "admin")), 1, 0)
| eval all_ips = mvappend(src_ip, dest_ip)
```

---

## 10. Combining Searches

### Subsearches `[ ... ]`
A search inside square brackets runs first, and its results become a filter for the outer search.
```spl
index=web
    [ search index=threat_intel | fields clientip ]
| stats count by clientip
```
> Subsearches are limited by default (around 10,000 results and 60 seconds). Keep them small.

### `return` / `format`
Control what a subsearch hands back.
```spl
index=web [ search index=auth action=failure | top limit=1 src_ip | return clientip=src_ip ]
```

### `join`
Joins two result sets on a shared field (similar to SQL). Default is an inner join.
```spl
index=web
| join type=left user [ search index=hr | fields user, department ]
| table user, uri, department
```
> `join` is slow and has subsearch limits. Where possible, use `stats` (see below) or a lookup instead.

### The `stats` alternative to `join`
Search both datasets at once and group by the shared field:
```spl
(index=web) OR (index=hr)
| stats values(uri) AS uris, values(department) AS department by user
```

### `append`
Adds the results of a subsearch to the bottom of the current results.
```spl
index=web | stats count AS web_events
| append [ search index=firewall | stats count AS fw_events ]
```

### `appendcols`
Adds subsearch results as new columns, side by side.
```spl
index=web | timechart span=1h count AS web
| appendcols [ search index=app | timechart span=1h count AS app ]
```

### `multisearch`
Runs several streaming searches at the same time and merges the events.
```spl
| multisearch
    [ search index=web status=500 ]
    [ search index=app level=ERROR ]
| stats count by index
```

### `transaction`
Groups related events into one transaction (for example, a user session). Creates `duration` and `eventcount` fields.
```spl
index=web | transaction clientip maxspan=30m maxpause=5m
index=mail | transaction message_id startswith="queued" endswith="delivered"
```
> `transaction` is resource-heavy. Use `stats` with `earliest`/`latest`/`range(_time)` when you can.

---

## 11. Lookups

Lookups add data from CSV files or KV stores to your results.

### `lookup`
Matches a field in your events against a lookup table and adds fields from it.
```spl
index=web | lookup user_info.csv user OUTPUT department, manager
index=web | lookup geo_lookup ip AS clientip OUTPUTNEW country
```
- `OUTPUT` overwrites existing fields. `OUTPUTNEW` only fills them if they don't exist yet.

### `inputlookup`
Reads a lookup table as the search results (must start with `|`).
```spl
| inputlookup user_info.csv
| inputlookup user_info.csv where department="IT"
```

### `outputlookup`
Writes the current results to a lookup table.
```spl
index=auth action=success | stats latest(_time) AS last_login by user
| outputlookup last_logins.csv

| outputlookup append=true watchlist.csv
```

### Using a lookup as a watchlist
```spl
index=firewall [ | inputlookup bad_ips.csv | rename ip AS dest_ip | fields dest_ip ]
```

---

## 12. Advanced Statistics

### `foreach`
Runs the same `eval` on several fields. `<<FIELD>>` stands for each field name.
```spl
| foreach bytes_* [ eval <<FIELD>> = round('<<FIELD>>' / 1024, 2) ]
```

### `fieldsummary`
Summarises every field: count, distinct count, min, max, top values.
```spl
index=web | head 1000 | fieldsummary
```

### `anomalydetection`
Finds unusual events.
```spl
index=web | anomalydetection
```

### `cluster`
Groups similar events together (handy for finding patterns in error messages).
```spl
index=app level=ERROR | cluster showcount=true | table cluster_count, _raw
```

### `collect`
Saves search results into a (summary) index.
```spl
index=web | stats count by host | collect index=summary_web
```

---

## 13. Metadata & Fast Searches

### `tstats`
Very fast statistics on indexed fields (or accelerated data models). Must start with `|`.
```spl
| tstats count where index=* by index, sourcetype
| tstats count where index=web by _time span=1h
| tstats latest(_time) AS last_event where index=* by host
| tstats count from datamodel=Authentication where Authentication.action=failure by Authentication.user
```

### `metadata`
Shows hosts, sources or sourcetypes with first/last event times.
```spl
| metadata type=hosts index=main
| metadata type=sourcetypes index=*
```

### `rest`
Queries Splunk's REST API from search.
```spl
| rest /services/server/info
| rest /services/saved/searches | table title, search, cron_schedule
| rest /services/authentication/users | table title, roles
```

### `eventcount`
Counts events in indexes.
```spl
| eventcount summarize=false index=*
```

---

## 14. Geo & IP Commands

### `iplocation`
Adds location fields (`City`, `Country`, `Region`, `lat`, `lon`) for IP addresses.
```spl
index=web | iplocation clientip | stats count by Country
```

### `geostats`
Statistics grouped by location, used for map visualisations.
```spl
index=web | iplocation clientip | geostats count by status
```

---

## 15. Testing & Utility Commands

### `makeresults`
Creates fake results. Great for testing `eval`, `rex` and so on without real data.
```spl
| makeresults
| eval message="user=alice action=login"
| rex field=message "user=(?<user>\w+)"

| makeresults count=5 | streamstats count AS n
```

### `gentimes`
Generates time ranges.
```spl
| gentimes start=-7 | eval day=strftime(starttime, "%Y-%m-%d")
```

### `noop`, `history`, `audit`
```spl
| history                                        ``` your recent searches ```
index=_audit action=search | table _time, user, search
```

### Internal indexes worth knowing
| Index | Contains |
|---|---|
| `_internal` | Splunk's own logs (errors, license use, forwarders) |
| `_audit` | Who searched what and user actions |
| `_introspection` | Resource usage of Splunk itself |

```spl
index=_internal sourcetype=splunkd log_level=ERROR | stats count by component
index=_internal source=*license_usage.log type=Usage | stats sum(b) AS bytes by idx
```

---

## 16. Common Use-Case Searches

### Failed logins by user (Windows)
```spl
index=wineventlog EventCode=4625
| stats count by user, src_ip
| where count > 5
| sort - count
```

### Brute force: many failures then a success
```spl
index=auth (action=failure OR action=success)
| stats count(eval(action="failure")) AS failures,
        count(eval(action="success")) AS successes by user, src_ip
| where failures > 10 AND successes > 0
```

### Top error-producing pages
```spl
index=web status>=500
| stats count by uri
| sort - count
| head 10
```

### Error rate percentage over time
```spl
index=web
| timechart span=1h count(eval(status>=500)) AS errors, count AS total
| eval error_rate = round(errors / total * 100, 2)
```

### Hosts that stopped sending data
```spl
| tstats latest(_time) AS last_seen where index=* by host
| eval minutes_ago = round((now() - last_seen) / 60)
| where minutes_ago > 60
| convert ctime(last_seen)
```

### First time seen (new users/processes)
```spl
index=proc
| stats earliest(_time) AS first_seen by process_name
| where first_seen > relative_time(now(), "-24h")
| convert ctime(first_seen)
```

### Large data transfers
```spl
index=firewall
| stats sum(bytes_out) AS total_out by src_ip, dest_ip
| eval MB = round(total_out / 1024 / 1024, 2)
| where MB > 500
| sort - MB
```

### Compare today vs last week
```spl
index=web earliest=-7d@d latest=now
| timechart span=1h count
| timewrap 1w
```

### Session duration without `transaction`
```spl
index=web
| stats earliest(_time) AS start, latest(_time) AS end, count by session_id
| eval duration_min = round((end - start) / 60, 1)
```

---

## 17. Performance Tips

1. **Always specify `index=`** (and `sourcetype=` if you can). Searching `index=*` is slow.
2. **Use the narrowest time range** you need.
3. **Filter early.** Put search terms in the first part of the search, before any pipes.
4. **Use `fields`** early to drop fields you don't need.
5. **Prefer `stats` over `join` and `transaction`**: it's much faster and has no subsearch limits.
6. **Use `tstats`** for counts over indexed fields or accelerated data models.
7. **Avoid leading wildcards** like `*error`. They can't use the index efficiently.
8. **Keep subsearches small** (they have result and time limits).
9. **Use the Job Inspector** (Job → Inspect Job) to see what part of a search is slow.
10. **Transforming commands** (`stats`, `chart`, `timechart`) should come as early as practical so fewer events are passed along.

---

## 18. Quick Reference Table

| Command | Purpose |
|---|---|
| `search` | Filter results |
| `where` | Filter using expressions |
| `regex` | Filter with a regular expression |
| `dedup` | Remove duplicates |
| `head` / `tail` | First / last N results |
| `table` | Display chosen fields as a table |
| `fields` | Keep or remove fields |
| `rename` | Rename fields |
| `sort` | Sort results |
| `stats` | Aggregate statistics |
| `eventstats` | Add aggregates to each event |
| `streamstats` | Running statistics |
| `top` / `rare` | Most / least common values |
| `timechart` | Statistics over time |
| `chart` | Statistics by any field |
| `bin` | Group values into buckets |
| `eval` | Calculate or create fields |
| `rex` | Extract fields with regex |
| `spath` | Extract JSON/XML fields |
| `makemv` / `mvexpand` | Create / expand multivalue fields |
| `lookup` | Enrich with lookup data |
| `inputlookup` / `outputlookup` | Read / write lookup tables |
| `join` | Join two result sets |
| `append` / `appendcols` | Add rows / columns from a subsearch |
| `transaction` | Group related events |
| `tstats` | Fast stats on indexed data |
| `metadata` | Host/source/sourcetype info |
| `rest` | Query the Splunk REST API |
| `iplocation` | IP to location |
| `fillnull` | Replace null values |
| `makeresults` | Generate test results |
| `timewrap` | Compare time periods |
| `collect` | Save results to an index |

---

## Resources

- [Splunk Search Reference (official docs)](https://docs.splunk.com/Documentation/Splunk/latest/SearchReference/WhatsInThisManual)
- [Splunk Quick Reference Guide (PDF)](https://www.splunk.com/en_us/resources/splunk-quick-reference-guide.html)
- [Splunk Community / Answers](https://community.splunk.com/)

---
