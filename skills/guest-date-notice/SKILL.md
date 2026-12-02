---
name: guest-date-notice
description: "Checks a guest notice against the stay dates. Use when your lease asks you to report a guest."
license: MIT
---

# Guest dates

The end date is after the start date, and both dates are in the note.

This is for Tenants telling a landlord about a guest stay. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the start date, the end date, and the note that names both.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "start": "2026-08-03",
  "end": "2026-08-06",
  "note": "Guest Sam stays 2026-08-03 through 2026-08-06."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the two dates and the note. Do not send it.

Ask: Ship it, or change it?
