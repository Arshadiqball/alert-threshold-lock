# alert-threshold-lock

People copying an alert threshold from the SLO note.

The threshold is the number in the SLO note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/alert-threshold-lock
```

Manual:

```bash
cp -r skills/alert-threshold-lock ~/.claude/skills/alert-threshold-lock
```

## Command

```bash
python skills/alert-threshold-lock/scripts/check.py check skills/alert-threshold-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
