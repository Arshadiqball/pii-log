# pii-log

People deciding which fields may be logged.

Every field is on the approved list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/pii-log
```

Manual:

```bash
cp -r skills/pii-log ~/.claude/skills/pii-log
```

## Command

```bash
python skills/pii-log/scripts/check.py check skills/pii-log/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
