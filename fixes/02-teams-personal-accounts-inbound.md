# Fix 2: Teams: personal accounts can't message staff

**Baseline check:** MS.TEAMS.2.2v2 · **Result:** Fail → **Pass**

## What was wrong
Anyone with a free, personal Teams account could start a chat with Contoso staff. Personal accounts are "unmanaged": no company checks who owns them.

## Why it matters
In 2023, security researchers saw criminals send malware called DarkGate through Teams chats from outside accounts. The messages looked like normal work files. Anyone can make a personal account in minutes, so this is an easy way in.

## What I changed
I blocked personal Teams accounts from **starting** chats with Contoso staff.

## Before → After

| Setting | Before | After |
|---|---|---|
| `AllowTeamsConsumerInbound` (personal accounts can start chats) | True | **False** |
