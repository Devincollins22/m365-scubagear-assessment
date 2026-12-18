# Fix 5: Teams: only staff skip the meeting lobby

**Baseline check:** related to MS.TEAMS.1.3v1 and 1.4v1. Both already passed, so this fix goes a step beyond the baseline.

## What was wrong
The **lobby** is a waiting room for meetings. Before this fix, everyone in the company **including guests** went straight into meetings.

## Why it matters
In 2020, "Zoombombing" was in the news. Uninvited people jumped into online classes and meetings and shared offensive content. A lobby lets the organizer check who's knocking before letting them in. Guests are outsiders, so they should wait too.

## What I changed
Now only Contoso's own staff skip the lobby. Guests, anonymous users and people who dial in by phone all wait to be let in.

I checked three related settings first. They were already safe, so I didn't change them:
- Anonymous users can't start meetings.
- People dialing in by phone can't skip the lobby.
- Outside people can't take control of a shared screen.

## Before → After

| Setting | Before | After |
|---|---|---|
| `AutoAdmittedUsers` (who skips the lobby) | EveryoneInCompany (includes guests) | **EveryoneInCompanyExcludingGuests** |
