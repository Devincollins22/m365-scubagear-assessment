# Fix 4: Teams: no email into channels

**Baseline check:** MS.TEAMS.4.1v1 · **Result:** Fail → **Pass**

## What was wrong
Every Teams channel had a hidden email address. Anyone who learned that address could email messages and attachments straight into the channel.

## Why it matters
For example, if a channel's address leaked in an old forwarded email, a scammer could post a fake "invoice" into the team's shared space. It would look like it came from inside the company. That address isn't watched like a normal inbox, so nobody would notice.

## What I changed
I turned off the "email into channel" feature for the whole organization.

## Before → After

| Setting | Before | After |
|---|---|---|
| `AllowEmailIntoChannel` | True | **False** |
