# storage-class

People choosing an object storage class.

The class is standard or glacier.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/storage-class
```

Manual:

```bash
cp -r skills/storage-class ~/.claude/skills/storage-class
```

## Command

```bash
python skills/storage-class/scripts/check.py check skills/storage-class/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
