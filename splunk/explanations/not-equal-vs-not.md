# `!=` vs `NOT` in SPL

[← Back to the SPL cheat sheet](../spl-cheatsheet.md)
[Jump to stats](#SPL-basics)

## Summary

| Syntax | Returns |
|---|---|
| `status!=200` | Events where `status` **exists** and isn't 200 |
| `NOT status=200` | Same as above **plus** events with no `status` field at all |

The difference only matters for events that **don't have the field at all**.

---

## Example

Say the index has these 5 events:

| Event | status | Note |
|---|---|---|
| 1 | 200 | |
| 2 | 404 | |
| 3 | 500 | |
| 4 | *(none)* | event has no status field |
| 5 | *(none)* | event has no status field |

Events 4 and 5 could be a server startup message, a log line in a different format, or a line where the field didn't get extracted.

### `status!=200`

This means: **the event has a status field, and its value is not 200.**

| Event | status |
|---|---|
| 2 | 404 |
| 3 | 500 |

Result: **2 events.** Events 4 and 5 are dropped because they have no status to compare.

### `NOT status=200`

This means: **take everything, then remove the events where status equals 200.**

| Event | status |
|---|---|
| 2 | 404 |
| 3 | 500 |
| 4 | *(none)* |
| 5 | *(none)* |

Result: **4 events.** Only event 1 is removed, so events 4 and 5 stay in.

---

## How to remember it

- `!=` asks a question about the field's value, so the field has to exist.
- `NOT` flips a match: anything that doesn't match `status=200` is kept, including events that have no status at all.

---

## Try it yourself

Paste this into Splunk to create fake data (no real logs needed):

```spl
| makeresults count=5
| streamstats count AS event
| eval status=case(event=1, 200, event=2, 404, event=3, 500)
| search status!=200
```

`case()` gives events 4 and 5 no value, so they have no status field. Run it once with `status!=200`, then change the last line to `| search NOT status=200` and compare the two results.

---

## When it matters

| Goal | Use |
|---|---|
| Only real error codes (ignore events without a status) | `status!=200` |
| Everything that isn't a success, including odd events | `NOT status=200` |
| Only events that are missing the field | `NOT status=*` |

`status=*` means "status exists with any value", so `NOT status=*` finds events without it.
