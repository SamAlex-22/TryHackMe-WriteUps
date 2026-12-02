# Who's Home - TryHackMe Writeup

## Room Overview

Who's Home is a beginner-friendly Linux-based (ElfOS) blue team challenge. Instead of exploiting a vulnerability, the goal is to investigate a machine and identify a suspicious login using three main sources of information:

1. Users and group management - the list of existing users and their groups
2. Event viewer / system logs - records of system, application, and security events (login activity)
3. Mail - internal messages that give context about who should and shouldn't be logging in

Goal: Identify and disable the suspicious account.

Note: There is also a backup account present on the system, which is expected and not part of the investigation.

## Step 1: Setting the Timeline

The first hint given was:

Anyone logging in after 30th November, 18:00 might be suspicious.

This timestamp is used as a filter when going through the login/event logs. Any login activity after this time becomes a candidate worth checking, rather than assuming the first odd entry is automatically the answer.

## Step 2: Gathering Context from Mail

Logs alone only show that someone logged in, not whether they were supposed to. The mail hints fill in that gap:

- Vihari: IT lead. Everyone else is off for Christmas, but Vihari will log in remotely to keep an eye on security for Wareville.
- Holly: Away until January. Town will manage her records while she is off.
- Buzz: A new intern (newcomer), not expected to have unusual or late access yet.

So three accounts are explained:
- Vihari's login is expected (remote work for security reasons)
- Holly is confirmed away, with her tasks handed over
- Buzz is new and not expected to show unusual activity

## Step 3: Cross-Referencing Users and Logs

After listing all users and groups on the system and comparing them against:

- Who is expected to log in (from the mail hints)
- Who actually logged in after the 30th Nov, 18:00 cutoff (from the logs)

Every account lines up with an explanation except one: betty_user

- No mail mentions her
- No reason is given for remote or late access
- Her login falls inside the suspicious time window

This account stands out simply because it has no explanation, while every other account does.

## Step 4: Remediation

Once betty_user is identified as the suspicious account:

1. Open the user and group management area
2. Locate the betty_user account
3. Disable the account

Room solved - suspicious login removed.

## Lessons Learned

1. Logs alone are not enough - you need context (who is supposed to be active) to judge what is normal
2. Elimination is a valid way to investigate - the suspicious account is the one nobody can explain, not necessarily the one that looks obviously malicious
3. A clear timestamp turns a vague "find something weird" task into a structured, filterable investigation
4. Backup or rarely-used accounts should always be noted during an investigation, even if they turn out to be legitimate

## Skills Practiced

- Reviewing user and group information on a Linux system
- Reading and filtering system/login logs
- Correlating human context (mail) with technical evidence
- Basic incident response reasoning
- Disabling a suspicious account
