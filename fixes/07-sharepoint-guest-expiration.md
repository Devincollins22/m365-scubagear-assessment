# Fix 7: SharePoint: guest access expires on its own

**Baseline check:** none directly. This is extra protection ("defense in depth") that supports the SharePoint sharing checks.

## What was wrong
Once a guest was given access to SharePoint or OneDrive files, that access never ended, even after the project was over.

## Why it matters
Here's an example. A contractor helps with a project in spring. By winter, nobody remembers they still have access. If their account is hacked, the attacker can get into Contoso's files too. Old, forgotten access is one of the most common gaps in a security review.

## What I changed
Guest access now ends automatically after **30 days**. If the person still needs it, the file owner can share again.

## Before → After

| Setting | Before | After |
|---|---|---|
| `ExternalUserExpirationRequired` (guest access expires) | False | **True** |
| `ExternalUserExpireInDays` (after how many days) | 60 | **30** |
