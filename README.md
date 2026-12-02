# scholarship-fact-lock

Students writing a scholarship answer from a real activity log.

Every number in the answer is in the log. No guaranteed award.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/scholarship-fact-lock
```

Manual:

```bash
cp -r skills/scholarship-fact-lock ~/.claude/skills/scholarship-fact-lock
```

## Command

```bash
python skills/scholarship-fact-lock/scripts/check.py check skills/scholarship-fact-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
