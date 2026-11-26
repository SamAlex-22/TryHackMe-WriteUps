<img width="1422" height="310" alt="image" src="https://github.com/user-attachments/assets/9d3205b1-30f7-45fa-9187-54f8a0fa4849" />


Enumeration using nmap and dirsearch

<img width="1375" height="480" alt="Screenshot 2026-11-26 at 11 18 20 PM" src="https://github.com/user-attachments/assets/8f02ef58-b90c-4ac2-bd30-a612b15def56" />

SNMP's equivalent of a password, except historically a shockingly large number of devices ship with predictable defaults (public, private, or here, openview). You found it's openview, and it granted you read access, confirmed by that system banner:

Hardware: Intel64 Family 6 Model 79 Stepping 1 AT/AT COMPATIBLE - Software: Windows Version 6.3 (Build 17763 Multiprocessor Free)

That's just the sysDescr OID (basically "tell me what you are") — a tiny slice of what SNMP can expose. The real value comes from walking the entire tree.

Why SNMP on Windows is such a big deal

SNMP has well-known OIDs (think of them as addressable "paths" in a big tree of system info) that, on a Windows host specifically, can expose things most other services won't:

Installed software list (yes, really — including versions)
Running processes
Running services
Local user accounts (sometimes)
Network interfaces/shares


<img width="1432" height="126" alt="image" src="https://github.com/user-attachments/assets/3ce30381-829a-4ee1-96bf-8001c2e53333" />


OID 1.3.6.1.4.1.77.1.2.25 (svUserTable) is famous in penetration testing because querying it on a Windows machine dumps a list of local Windows user accounts





• Origin: It belongs to the legacy LAN Manager MIB-II (LanMgr-Mib-II-MIB), indicated by the enterprise number 77.
• Security impact: If SNMP is enabled on a Windows host with a readable community string (like public), anyone can extract valid usernames (tracked as CVE-1999-0499 on Tenable).
• Attack utility: Attackers use these harvested usernames for downstream password spraying or brute-force attacks against RDP, SMB, or WinRM.


<img width="1433" height="366" alt="image" src="https://github.com/user-attachments/assets/8efb00ca-b526-49c5-98c7-e81d05420359" />


OSINT on Jareth 

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/23f030b7-b947-470c-8019-d6f88f34101e" />


Question for you: which of these three would you pick to try first, and why? Think about:

Which one gives you the richest feedback (e.g., SMB login attempts are fast and let you enumerate shares immediately on success)
Which one is "quietest"/safest to test repeatedly without locking the whole GUI session
Which one, if it does lock the account, has the least annoying consequence for you to recover from

(My steer: SMB is usually the standard first choice for this exact reason — fast feedback loop, and tools like nxc/hydra handle it well.)


<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/6b5b847b-8ac1-4e80-bbff-4d4d0b6945ac" />

<img width="932" height="64" alt="image" src="https://github.com/user-attachments/assets/899b6083-05d0-4ec5-a0ad-041788fd96bc" />



<img width="1436" height="234" alt="image" src="https://github.com/user-attachments/assets/2fb87f6a-f4a0-44a3-a576-784d0168536b" />


Look closely: only the three default shares exist — ADMIN$, C$, IPC$ — and notice ADMIN$ and C$ have no permissions listed at all (blank), while IPC$ shows READ. That blank permission column means Jareth has no access to ADMIN$/C$ — consistent with what we guessed earlier, that this is a non-admin account. There's no custom share here to dig through; this box isn't hiding files for you in SMB shares. This lead is closed.

IPC$ with READ just means you can use named pipes for things like RPC enumeration (not file browsing) — which actually is still useful, see below.

A standard domain/local user with no special group membership is often explicitly blocked from WinRM, even with correct creds. Given SMB already told you Jareth isn't an admin, there's a real chance WinRM will reject the login for the same underlying reason (insufficient privilege), not a wrong password.

But don't assume — verify it. It costs nothing to try:

evil-winrm -i 10.49.176.106 -u Jareth -p sarah

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/ced5eaaa-3ad9-41e4-a606-97de62117965" />

Locating user.txt

Get-ChildItem -Path C:\ -Filter user.txt -Recurse -ErrorAction SilentlyContinue

Get-Content "C:\Users\Jareth\Desktop\user.txt"

<img width="1325" height="404" alt="image" src="https://github.com/user-attachments/assets/751a76ad-6f82-4619-8088-3381615b5b58" />

even if THM labs are usually more permissive. Let's reason through it rather than just hoping for the best.

Check first — don't assume either way
Get-MpComputerStatus

This tells you if Windows Defender (the built-in AV) is active, and what its real-time protection status is. Also check:

Get-MpPreference | Select-Object DisableRealtimeMonitoring, ExclusionPath, ExclusionExtension

Interesting side note: that last one — ExclusionPath/ExclusionExtension — sometimes reveals AV exclusions that an admin configured, which can literally tell you a safe folder to drop tools in without triggering detection. Worth checking regardless of whether AV is on.


<img width="1413" height="361" alt="image" src="https://github.com/user-attachments/assets/fb904eb4-7786-48ca-bd26-be93c83c707c" />


Both Get-MpComputerStatus and Get-MpPreference work by querying WMI/CIM (Windows' management/instrumentation layer) under the hood. "Cannot connect to CIM server. Access denied" means Jareth doesn't have permission to query WMI for this specific class of info — this is a standard Windows permission boundary, consistent with everything else you've learned about this account: it's a non-admin, restricted user. Querying Defender's live status via WMI typically requires admin rights.

So — this isn't a dead end on its own, it's actually confirming the privilege picture you've been building: Jareth is low-privileged across the board (no admin SMB shares, now no WMI access either). This is useful context for later privesc.

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/b2315154-00b3-42d6-b3f2-4c0890b0f2e6" />

Winpeas just lead me to a dead end ,no useful findings for me 

On manual enumeration ,found the recycle bin is accessible ,checked the files deleted by the user by retrieving the SID of the user 

> gci -Force

> Get-LocalUser -Name $env:USERNAME | Select sid

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/763321fe-b4d3-4901-a077-b38d51996c3d" />

JACKPOT ! We got the two major file 

Sam.bak - Stores user and group hashes but encrypted
System.bak - Hive:Contains certain things ,one is the bootkey(syskey), a machine-specific secret generated at install time, used to encrypt the SAM hashes.

So the relationship is: SAM = the locked box, SYSTEM = the key to that box. Neither file alone gives you anything usable — you need both together. That's exactly why tools like secretsdump.py require you to supply both files: it uses SYSTEM to derive the boot key, uses that to decrypt SAM's contents, and outputs the resulting plaintext NTLM hashes for every local account.

This is also why these files are normally locked/inaccessible while Windows is running (the OS has them open continuously) — the only reason you could get them here is because stale backup copies were left behind and deleted into the Recycle Bin, bypassing the usual "file is in use" protection entirely. That's the actual vulnerability/misconfiguration this room was testing
<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/1eef6248-e902-4aca-9f70-0046817c37b7" />

Let's crack it by a tool impacket-secretsdump

> impacket-secretsdump -sam sam.bak -system system.bak local


<img width="1072" height="256" alt="image" src="https://github.com/user-attachments/assets/d541e4ea-82df-4baf-a9f7-6f431c0b4064" />

Now time for pass the hash attack using evil-winrm 

> evil-winrm -u Administrator -H 6bc99ede9edcfecf9662fb0c0ddcfa7a -i 10.49.143.160

<img width="1356" height="251" alt="image" src="https://github.com/user-attachments/assets/9ce0f99b-f79d-41f2-ae48-5b097c708113" />



<img width="821" height="103" alt="image" src="https://github.com/user-attachments/assets/f36898cd-7de3-4cd7-bec2-1ec6a1efe372" />
