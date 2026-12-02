# net-terms-date

People setting a due date on a bill.

The terms are one of the three allowed values. The due date is after the issue date.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/net-terms-date
```

Manual:

```bash
cp -r skills/net-terms-date ~/.claude/skills/net-terms-date
```

## Command

```bash
python skills/net-terms-date/scripts/check.py check skills/net-terms-date/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
