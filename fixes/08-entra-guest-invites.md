# Fix 8: Entra ID: only admins can invite guests

**Baseline check:** MS.AAD.8.2v1 · **Result:** Warning → **Pass**

## What was wrong
**Entra ID** is Microsoft's system for user accounts and sign-ins. Before this fix, **anyone** in the organization could invite an outside person in as a guest.

## Why it matters
Here's an example. An attacker who steals one regular user's password could invite their own outside account in as a guest. That gives them a second way back in, even after the stolen password is changed. Limiting invites to admins closes that path. It also means someone is always watching who gets added.

## What I changed
Only admins, and users given the special **Guest Inviter** role, can now invite guests.

I also checked a related setting: what guests can see in the user directory. It was already on the safest option (guests see only their own account), so I didn't change it.

## Before → After

| Setting | Before | After |
|---|---|---|
| Guest invite settings | Anyone in the organization | **Only users assigned to specific admin roles** |
| Guest user access | Most restrictive | Most restrictive (no change) |
