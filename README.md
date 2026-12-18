# ScubaGear M365 Security Assessment + Remediation

I checked the security settings of a small Microsoft 365 business account, fixed what I could, and checked again to prove the fixes worked.

![Before and after chart](images/before-after-chart.png)

## The short version

| | Pass | Warning | Fail |
|---|---|---|---|
| **First scan** | 21 | 33 | 43 |
| **Rescan (after fixes)** | **42** | **31** | **24** |
| **Change** | +21 | −2 | −19 |

The number of passed checks doubled. Failed checks dropped by almost half.

## What I did and why

**The account:** Microsoft 365 Business Standard with 2 users. Microsoft 365 is the package that includes Outlook email, Teams, SharePoint and OneDrive. In this write-up the company is called **Contoso**, and every real name and ID has been replaced.

**The tool:** [ScubaGear](https://github.com/cisagov/ScubaGear) v2.0.0. It's a free tool from CISA, the U.S. government's cybersecurity agency.
- ScubaGear reads your Microsoft 365 settings and compares them to CISA's **SCuBA baselines**. A baseline is a checklist of safe settings.
- Each check comes back as **Pass**, **Warning** (a "should" item) or **Fail** (a "shall" item, which is required).

**Why:** Most cloud break-ins don't need clever hacking. Attackers look for settings that were left open, like sharing turned on for everyone, or strangers allowed to message your staff. A baseline scan finds those open doors quickly.

**My method:**
1. **Scan.** I ran ScubaGear to get a starting score.
2. **Plan.** For each failed check, I wrote down the setting, its current value, the safe value and the reason.
3. **Change carefully.** I made one approved change at a time and logged it with its before and after values.
4. **Rescan.** I ran ScubaGear again to confirm each fix worked.

## Results by product

| Product | What it is | Before (P / W / F) | After (P / W / F) |
|---|---|---|---|
| Entra ID | Sign-ins and user accounts | 4 / 8 / 19 | 10 / 7 / 14 |
| Exchange Online | Email | 4 / 2 / 6 | 7 / 2 / 3 |
| Defender (Security Suite) | Malware and phishing protection | 6 / 8 / 3 | 7 / 8 / 2 |
| SharePoint / OneDrive | File storage and sharing | 0 / 0 / 8 | **7 / 0 / 1** |
| Teams | Chat and meetings | 5 / 6 / 3 | **9 / 5 / 0** |
| Power Platform | Low-code apps and automation | 2 / 1 / 4 | 2 / 1 / 4 |
| Power BI | Reports and dashboards | 0 / 8 / 0 | 0 / 8 / 0 |

P = Pass, W = Warning, F = Fail. A few checks in each scan were "manual" or "error" items, so the rows don't add up to the same total.

![Failed checks by product](images/fails-by-product-chart.png)

## Top fixes, explained simply

Each fix has its own page in [`fixes/`](fixes/), with what was wrong, why it matters, what I changed, and the before and after values.

| Fix | In plain words |
|---|---|
| [Teams: outside companies](fixes/01-teams-outside-organizations.md) | Staff can no longer chat with any Teams user from any company. |
| [Teams: personal accounts can't message us](fixes/02-teams-personal-accounts-inbound.md) | Strangers with free personal Teams accounts can't start chats with staff. |
| [Teams: we can't message personal accounts](fixes/03-teams-personal-accounts-outbound.md) | Staff can't start chats with personal accounts either. |
| [Teams: no email into channels](fixes/04-teams-email-into-channels.md) | Team channels no longer accept email from the internet. |
| [Teams: meeting lobby](fixes/05-teams-meeting-lobby.md) | Only Contoso staff skip the meeting waiting room. |
| [SharePoint: guests re-prove who they are](fixes/06-sharepoint-guest-verification.md) | Guests must enter an emailed code again every 30 days. |
| [SharePoint: guest access expires](fixes/07-sharepoint-guest-expiration.md) | Guest access ends on its own after 30 days. |
| [Entra ID: who can invite guests](fixes/08-entra-guest-invites.md) | Only admins can invite outside people into the account. |

**Note:** Some checks also moved from Fail to Pass because of changes made **before** my change log was started, for example:
- app consent and app registration (Entra ID)
- auto-forwarding to outside email addresses, and calendar sharing (Exchange)
- audit logging (Defender)
- the SharePoint sharing level

The rescan confirms those settings are now correct. But I don't have their before values written down, so they don't have their own fix pages.

## What's left and why

### License gaps (need a paid upgrade)
A **license** is the paid plan that unlocks features. Business Standard doesn't include these:

| Missing feature | What it does | Checks it would fix |
|---|---|---|
| **Conditional Access** (Entra ID P1) | Rules like "require MFA" (a second sign-in step, like a phone code) or "block old, unsafe sign-in methods" | Blocking legacy sign-ins, MFA for all users, phishing-resistant MFA for admins |
| **Risk-based protection and PIM** (Entra ID P2) | Blocks risky sign-ins automatically. PIM gives admins their powers only when they need them. | High-risk users and sign-ins, admin role alerts and approvals, risky AI agents |
| **Defender for Office 365** | Scans email attachments and links, and adds stronger alert rules | Safe Attachments and Safe Links checks (shown as "errors" because the features aren't there), and required alerts |
| **Purview Data Loss Prevention** (E3/E5) | Stops staff from emailing out private data like Social Security numbers | The data loss prevention check |

**Microsoft 365 Business Premium** covers most of these gaps for small businesses.

### Planned work
- **Power Platform:** let only admins create new environments (production, sandbox, trial and developer), and turn on **tenant isolation**, which blocks connections to other companies' accounts. These can be done on the current license.
- **Email (DMARC):** publish a strict DMARC record. DMARC is a DNS setting that tells other mail servers to reject fake email that pretends to come from Contoso.
- **Authenticator context:** make the Microsoft Authenticator app show where a sign-in request is coming from, so it's harder to trick a user into approving one.
- **Admin roles:** both users are Global Admins, the most powerful role. Some admin work should move to smaller, more limited roles.

## Lessons learned

1. **Check before you change.** Several settings were already safe. Reading the current values first kept me from making changes I didn't need, and it made my log honest.
2. **Have a backup sign-in method.** On my PC, the normal Microsoft sign-in pop-up (called WAM) didn't work. Instead I used:
   - **Device code sign-in** for Teams PowerShell: you type a short code at a Microsoft web page instead of using a pop-up.
   - **Running the SharePoint script in my own PowerShell window**, so I could sign in myself.
3. **Don't turn off security to make a tool work.** Windows **Smart App Control** (a feature that blocks untrusted programs) blocked one Microsoft sign-in file. I left Smart App Control on and found other ways to sign in.
4. **PowerShell 7 and Windows PowerShell 5.1 don't mix well.**
   - My first rescan failed because a 5.1 window started from PowerShell 7 used PowerShell 7's copy of a module, which 5.1 can't load.
   - The fix was to start 5.1 with its normal module paths, as a regular (non-admin) user.
   - No security settings had to change.
5. **Tools and baselines age.** The Teams setting for blocking Skype users no longer exists because Microsoft retired Skype. Expect some checklist items to go out of date.
6. **Licenses matter.** About half of the checks still failing need a higher license. A scan report is also a useful way to show a business owner what an upgrade would buy.

## Repo layout

```
README.md                 this page
fixes/                    one page per fix
reports/before/           sanitized ScubaGear report, first scan
reports/after/            sanitized ScubaGear report, rescan
images/                   charts and report screenshots
```

Open `reports/before/BaselineReports.html` or `reports/after/BaselineReports.html` in a browser to see the full reports.

| First scan | Rescan |
|---|---|
| ![First scan summary](images/report-before-summary.png) | ![Rescan summary](images/report-after-summary.png) |

## Privacy

- The tenant name, domains, tenant ID, report IDs, emails and object IDs were replaced with placeholders such as **Contoso**, `contoso.com` and `00000000-0000-0000-0000-000000000000`.
- Email signing keys in DNS records were removed.
- No raw ScubaGear JSON or CSV output is included.
