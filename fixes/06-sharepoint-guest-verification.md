# Fix 6: SharePoint: guests must re-prove who they are

**Baseline check:** MS.SHAREPOINT.3.3v2 · **Result:** Fail → **Pass**

## What was wrong
A **guest** is an outside person who has been given access to some files. When a guest opened a shared file, they proved who they were with a one-time code sent to their email. After that, they never had to prove it again.

## Why it matters
Here's an example. A guest leaves their job, but their old email inbox keeps working for a while, or someone else takes it over. Without a repeat check, whoever controls that inbox keeps getting into Contoso's files.

## What I changed
Guests now have to enter a fresh email code every **30 days**. The 30-day timer was already set, but the feature itself was turned off.

## Before → After

| Setting | Before | After |
|---|---|---|
| `EmailAttestationRequired` (guests must re-verify) | False | **True** |
| `EmailAttestationReAuthDays` (how often) | 30 | 30 (already correct) |
