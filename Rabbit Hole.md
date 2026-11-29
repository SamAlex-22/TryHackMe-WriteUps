1. Finding the injection (XSS attempt → accidental SQLi discovery)

They tried an XSS payload (<img src=...>) in the username, expecting it to fire when an admin viewed it somewhere. It didn't trigger the expected callback, but it did break the SQL query and throw a visible error — the quote character in the payload (") was the real culprit, not the HTML/JS. That's the pivot: "my XSS attempt accidentally proved SQLi instead." This matches exactly what happened in your own testing.

2. Confirming it's second-order

Registration and login both completed fine with no errors — the breakage only appeared later, on the last logins page. That means the dangerous, unsanitized use of your username happens in a different query (the one that builds the "last logins" display), not in the registration/login queries themselves. Same as what you found.

3. Finding column count (2, not 1)

Using UNION SELECT 1;# caused a "different number of columns" error → tells them the real query selects more than 1 column. Testing UNION SELECT 1,2;# worked and showed 2 in the output → confirms 2 columns, with the second column being the one actually rendered on the page. (Your own test found 1 column for a different target — that's fine, different challenge instances can have different underlying table structures. Column count isn't universal; you always have to test per-target.)

4. The 16-character truncation problem

Once they could inject arbitrary expressions into that second column, they noticed the displayed value always cut off at 16 characters — likely because the HTML/column width or some display logic truncates it. The fix: loop with SUBSTR(data, index, 16), incrementing index by 16 each time, concatenating results client-side in Python until a chunk comes back shorter than 16 (signaling end of string). Basic pagination over a single injectable text field, done purely in the script.

5. Enumerating the schema (standard SQLi recon pattern)

Once extraction technique worked, they walked the standard information_schema ladder:

schemata → list of databases (information_schema, web)
tables where table_schema="web" → table names (users, logins)
columns where table_schema=... and table_name=... → column names
Finally, SELECT group_concat(...) FROM web.users → actual row data

They found admin's password hash, but it's crackable only for the non-admin users — admin's hash resists cracking, meaning it's a strong/unique password. Dead end via brute force; they need the plaintext, not the hash.

6. The clever pivot: reading live queries via PROCESSLIST

This is the key insight of the whole writeup. Since they can't crack admin's hash, instead they go after the plaintext password at the moment it's used — not stored anywhere, but transiently present in the SQL text while the login query executes. information_schema.PROCESSLIST exposes exactly that: a live view of every query currently executing on the server, text and all.

Because admin logs in automatically once a minute, and because the login query includes a deliberate SLEEP(5) (that's literally why every login takes ~5 seconds — now you know the real cause, not just "anti-bruteforce"), there's a small, recurring 5-second window every 60 seconds where admin's actual login query — complete with their real password inside MD5('realpassword') — sits readable in PROCESSLIST.

7. Why the naive script fails at this, and the fix

Their original script does register→login→view, sequentially, each taking ~5s+ due to the blanket delay. That's too slow to reliably land requests inside admin's narrow 5-second window, especially since you need MANY 16-char chunks to capture the whole query string (longer than one window allows).

The fix: separate the slow part (registration/login) from the fast part (just re-visiting the homepage). They pre-register 15 accounts in advance (via threads, to do it in parallel rather than one-by-one), each with a different SUBSTR offset baked into its payload. Since the payload only "fires" when the homepage renders (not during registration/login), this means all 15 accounts are instantly ready to read their respective chunk, at any moment, with just a single fast GET / request per account.

Then they loop: fire all 15 fast GET requests simultaneously (via threads again), check if the lengths look consistent (sanity check that you captured a real, stable query rather than a half-written/partial one), and stitch the 15 chunks together. Keep repeating this every second until — by chance — they catch the window where admin's query happens to be running, capturing the real password hash's plaintext input.

8. The stacked-queries alternative (fancier, avoids the 16-char ceiling entirely)

Instead of relying on a narrow second column + SUBSTR pagination, they exploit that the injection point also supports stacked queries (; separating multiple statements in one go — UNION SELECT 1,2;DELETE FROM ...). This lets them run arbitrary SQL statements, not just SELECTs.

So they:

Alter the users table so the id column (which is also displayed on the page, alongside username) becomes a flexible VARCHAR instead of a rigid integer.
Run an UPDATE that sets admin's id field to whatever PROCESSLIST currently shows (unlimited length, no 16-char pagination needed!) — essentially turning the id column into a scratchpad to dump data into.
Poll the homepage repeatedly, checking for "User 1 - admin" (the default state meaning nothing useful was captured yet) — once the id field changes to something else, that's the captured login query, printed whole in one shot.
Clean up afterward (restore schema, delete injected throwaway accounts) — good practice, since you're actively modifying the real database schema here, which is far more invasive than read-only UNION extraction.
9. The finish

Whichever method works, they extract the literal plaintext that was passed into MD5() in admin's login query — i.e., the real password itself, in cleartext, never needing to crack any hash at all. Then it's just ssh admin@target with that password, and reading the flag file.
