---
name: employee-id-shape
description: "The id is E and four digits. Use when writing this id."
license: MIT
---

# Employee id

The id is E and four digits.

This is for People writing an employee id. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Write the id in the required shape.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "value": "E1042"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the id.

Ask: Ship it, or change it?
