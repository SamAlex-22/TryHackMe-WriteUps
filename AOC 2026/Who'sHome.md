# Who's Home — TryHackMe Writeup

![Difficulty](https://img.shields.io/badge/Difficulty-Easy--Medium-yellow)
![Category](https://img.shields.io/badge/Category-Windows%20%7C%20Blue%20Team-blue)
![Status](https://img.shields.io/badge/Status-Solved-success)

## Room Overview

**Who's Home** is a Windows-based defensive security (Blue Team) challenge that simulates a real-world incident response scenario. Unlike typical offensive rooms focused on exploitation, this challenge tests the analyst's ability to **correlate information across multiple sources** — user account data, system logs, and internal communications — to identify and respond to a suspicious login on a corporate machine.

The scenario places you in the role of a security analyst investigating "Wareville," a small organization where an unauthorized or suspicious account login needs to be identified and disabled.

**Goal:** Identify the suspicious account and disable it.

---

## Key Areas of Investigation

The room points to three critical sources of information, each representing a core pillar of Windows incident response:

| # | Area | Purpose |
|---|------|---------|
| 1 | **Users and Group Management** (`lusrmgr.msc`) | View all local user accounts, group memberships, and account status |
| 2 | **Event Viewer** (`eventvwr.msc`) | Review System, Application, and Security logs — particularly login/logon events |
| 3 | **Mail (Outlook)** | Gather contextual/human intelligence — who is expected to be where, and when |

This mirrors a real investigation: technical logs tell you *what* happened, but business context (who's on leave, who's remote, who's new) tells you *whether it's normal*.

---

## Step 1: Establishing the Timeline

The first core hint narrows the scope of the investigation:

> **Anyone logging in after 30th November, 18:00 might be suspicious.**

This timestamp becomes the filter applied against the **Security log** in Event Viewer (specifically **Event ID 4624** – successful logon events). Any login event occurring after this cutoff is treated as a candidate for suspicious activity, rather than assuming the *first* unusual login found is automatically the culprit.

---

## Step 2: Gathering Context from Mail

Logs alone don't tell the full story — they show *that* someone logged in, not *whether they were supposed to*. The mailbox fills that gap with context on each employee's expected status:

| Employee | Mail Context | Expected to Login? |
|---|---|---|
| **Vihari** | IT Lead. Everyone else is off for Christmas, but Vihari will log in remotely for the security of Wareville. | ✅ Expected (explicitly authorized) |
| **Holly** | Away until January. Town will manage her records in her absence. | ❌ Not expected |
| **Buzz** | A new intern (newcomer) — unlikely to have elevated or late-night access. | ❌ Not expected in this context |
| **Betty_user** | No mail, no explanation, no justification provided anywhere. | ❓ **Unaccounted for** |

---

## Step 3: Cross-Referencing Users, Logs, and Mail

Using the Users and Group Management console, the full list of local accounts is enumerated. Cross-referencing this list against:

- Who **should** be logged in (per the mail hints), and
- Who **did** log in after the `30th Nov 18:00` cutoff (per Event Viewer)

...every account is accounted for **except one**: `betty_user`.

- Vihari's login is explained (IT lead, remote security duty).
- Holly is confirmed off-site, with her responsibilities delegated.
- Buzz is a new intern, not expected to be active during this window.
- **Betty_user** has no corresponding explanation in any mail thread, no expected remote-access justification, and a login timestamp falling after the suspicious cutoff.

This is a classic example of **anomaly detection through elimination** — rather than looking for an obviously malicious signature, the suspicious account is the one that *doesn't fit the explained pattern*.

---

## Step 4: Remediation

With `betty_user` identified as the anomalous/suspicious account:

1. Open **Users and Group Management** (`lusrmgr.msc`)
2. Locate the `betty_user` account
3. Right-click → **Disable Account** (or set the "Account is disabled" flag in account properties)
4. Confirm the account status reflects as disabled

✅ **Room solved** — suspicious login neutralized.

---

## Lessons Learned

1. **Logs + Context > Logs alone.** Event Viewer told us *when* logins happened, but without the mailbox context, every late login could have looked equally suspicious.
2. **Elimination is a valid detection technique.** Not every investigation starts with a smoking gun — sometimes the threat is simply "the one account nobody can explain."
3. **Timestamps matter.** Defining a clear cutoff (30th Nov, 18:00) turned a vague "find something weird" task into a structured, filterable investigation.
4. **Backup/service accounts are a common blind spot.** The room's mention of a backup account is a reminder to always check for legacy or rarely-used accounts during IR — they're frequently the quiet entry point attackers abuse.
5. **Business context is part of the attack surface.** Knowing who's on leave, who's new, and who has legitimate remote access is just as important as technical log analysis in a real SOC environment.

---

## Skills Demonstrated

- Windows Event Viewer log analysis (Security logs, Logon events)
- Local user & group account auditing
- Correlating OSINT/HUMINT (mail context) with technical evidence
- Incident response reasoning and anomaly identification
- Account remediation (disabling compromised/suspicious accounts)

---

*Writeup prepared as part of my ongoing TryHackMe learning journey.*
*More writeups: [TryHackMe-WriteUps Repository](https://github.com/SamAlex-22/TryHackMe-WriteUps)*
