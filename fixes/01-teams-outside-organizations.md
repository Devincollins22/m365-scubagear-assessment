# Fix 1: Teams: block chat with outside companies

**Baseline check:** MS.TEAMS.2.1v2 · **Result:** Fail → **Pass**

## What was wrong
Any Teams user at **any** company in the world could find Contoso staff and start a chat or call with them.

## Why it matters
In 2023 Microsoft reported that a Russian hacking group called Midnight Blizzard used Teams chats from other companies' accounts to pose as "technical support". They tricked people into approving sign-ins. A chat inside Teams feels more trusted than an email, so people let their guard down.

## What I changed
Contoso doesn't chat with any outside companies in Teams, so I turned outside (external) access **off**. If Contoso needs to work with a partner later, that one company's domain can be added to an allow list.

## Before → After

| Setting | Before | After |
|---|---|---|
| `AllowFederatedUsers` (chat with outside Teams organizations) | True (anyone) | **False** (none) |
