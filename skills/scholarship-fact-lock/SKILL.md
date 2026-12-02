---
name: scholarship-fact-lock
description: "Checks a scholarship answer against the activity log. Use when drafting a scholarship essay or a short answer."
license: MIT
---

# Scholarship facts

Every number in the answer is in the log. No guaranteed award.

This is for Students writing a scholarship answer from a real activity log. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Activity log: tutored math for 2 years, 40 sessions.",
  "anchor": "activity log",
  "fact": "tutored math",
  "draft": "From my activity log, I tutored math for 2 years across 40 sessions."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
