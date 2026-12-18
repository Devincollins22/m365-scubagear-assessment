# Fix 3: Teams: staff can't message personal accounts

**Baseline check:** MS.TEAMS.2.3v2 · **Result:** Warning → **Pass**

## What was wrong
Contoso staff could start chats with any personal (unmanaged) Teams account.

## Why it matters
Once a chat exists, files and links can flow both ways. For example, an employee might chat with a "client" who is really a scammer, or send company files to their own personal account. Either way, data leaves the company where no one can see it.

## What I changed
I turned off chats with personal Teams accounts completely. Together with Fix 2, this blocks both directions.

## Before → After

| Setting | Before | After |
|---|---|---|
| `AllowTeamsConsumer` (chats with personal accounts allowed at all) | True | **False** |
