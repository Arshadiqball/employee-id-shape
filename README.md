# employee-id-shape

People writing an employee id.

The id is E and four digits.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/employee-id-shape
```

Manual:

```bash
cp -r skills/employee-id-shape ~/.claude/skills/employee-id-shape
```

## Command

```bash
python skills/employee-id-shape/scripts/check.py check skills/employee-id-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
