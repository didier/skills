---
name: ui-smells
description: Find and fix signs of AI-made interfaces. Load when you write or review UI copy, headers, labels, empty states, or test descriptions.
---

# UI Smells

Each smell has a sign, a cause, and a fix. Check every string you write against all of them.

## Context leakage

The interface explains its own backend, architecture, or prompt to the person who uses it.

### Signs

- `Built with Hugo. Written from Neovim.` The build tool is not the reader’s concern.
- `All files processed locally in your browser for privacy.` On an internal utility, nobody asked.
- `One campus. One app.` The client brief, shown as a headline.
- `Real services, no mocks.` An instruction to the model, copied into a test description.
- `Your upload is in the queue. Not processed yet.` The server’s state, not the person’s.
- `Save 3 contacts as known people`. A database field (`relation: known`) turned into a label.

### Cause

The model cannot tell the instructions it got from the text the reader needs.

### Fix

Read every string as the person who uses the tool. Ask: does this person care about the build tool, the data model, or the constraint? If not, delete the string. If the string must stay, say what it means to the person, not to the system.

- `Your upload is in the queue` → `Uploading…`
- `Save 3 contacts as known people` → `Save 3 contacts`
