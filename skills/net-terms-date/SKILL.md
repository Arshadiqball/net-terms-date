---
name: net-terms-date
description: "Allows due on receipt, net 15, or net 30, and requires the due date to fall after the issue date. Use when setting invoice terms or a due date."
license: MIT
---

# Net terms date

The terms are one of the three allowed values. The due date is after the issue date.

This is for People setting a due date on a bill. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Give the issue date, the terms, and the due date.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "issued": "2026-03-01",
  "due": "2026-03-31",
  "terms": "net 30"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show terms and both dates.

Ask: Ship it, or change it?
