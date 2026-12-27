# MirdaMail

A mail and calendar client for Linux, for Microsoft 365 and IMAP accounts. This is the signed apt repository with its packages. The source code is not published.

## Installation

Ubuntu 24.04 or newer, Linux Mint 22 or newer, x86_64 only.

1. Download the newest `mirdamail_<version>_amd64.deb` from [`pool`](https://github.com/mdiskuze/mirdamail-apt/tree/main/pool).
2. In Linux Mint open the file and choose Install Package. In Ubuntu run `sudo apt install ./mirdamail_*.deb` in the folder with the file.

The package adds this repository and its key to the system, limited to the package `mirdamail`. Newer versions are then offered by the application and come with the updates of the system. Nothing is installed without your confirmation in the application.

Fingerprint of the signing key: `63F0 8366 4588 FF78 F6B3 E5B7 405A F265 0910 B9FF`

To remove it: `sudo apt remove mirdamail`. Your mail and settings stay in the folders below until you delete them.

## Calendar of Microsoft 365

**The calendar, answers to invitations, automatic replies, rooms and the company address book use Exchange Web Services (EWS), which Microsoft is retiring in Exchange Online.** Since October 2026 it can depend on what the administrator of your organisation allows, and Microsoft has announced the final end from 1 April 2027 ([announcement](https://techcommunity.microsoft.com/blog/exchange/exchange-online-ews-your-time-is-almost-up/4492361)). There is no replacement in MirdaMail yet. Reading and sending mail does not use EWS.

Your organisation may restrict which mail programs can sign in to Microsoft 365.

## What is stored on your computer

| Where | What |
|---|---|
| `~/.config/mirdamail/` | accounts and settings |
| `~/.local/share/mirdamail/` | downloaded mail, attachments, the log (the folder can be changed in the settings) |
| the keyring of the system | passwords, sign-in tokens and API keys |

MirdaMail does not encrypt the downloaded mail. Keep it on an encrypted disk, the settings show whether the folder is on one.

## What the application connects to

There is no telemetry and no server of the author which your mail would pass through.

| When | Where |
|---|---|
| mail, calendar, signing in | the servers of your mail provider |
| setting up an account | the domain of your address and, when it does not answer, the Mozilla database of mail servers, which learns the domain |
| looking for a new version | this repository on GitHub Pages, can be switched off |
| company colours, on by default | the public website of a company you have already written to, to find its colour, can be switched off |
| remote pictures in a message | the servers of the sender, only after you allow it |
| unsubscribing from a mailing list | the address given by the sender, only after you click |
| AI | the service you choose (Claude, ChatGPT or another one with an API key), see below |

**AI is optional.** It needs a program or a key you install yourself. When you use it, the text of the messages it works with is sent to that service. By default you are asked first. An AI program you connect through the MCP server reads mail on its own, within what you allow in the settings.

## Security

The application was attacked on purpose before the release and what was found was repaired. The attacks covered forged senders and links, scripts and remote content in messages, dangerous attachments, fake mail servers, instructions for AI hidden in mail, the updates and the published flaws (CVE) of the libraries it uses.

- Scripts in messages do not run and content from the internet is not loaded without your permission.
- Attachments are read in a separate process without access to your files and the network.
- The MCP server never sends a message and never deletes one for good.
- Packages are signed, the system refuses a changed one.

**These are the author's own tests, not an independent audit, and they do not prove that there is no other flaw.** Some protections are not complete, for example hiding sign-in codes from AI, and an attack across several accounts has not been tried yet. The whole report is [at the end of this page](#security-report) and in the application, in the window Security tests.

## Reporting a problem

Write to [Issues](https://github.com/mdiskuze/mirdamail-apt/issues), in English or Czech. Add the version from the About window, your system and what you did.

**Issues are public.** Do not put mail, addresses, passwords, the log or pictures of the window with your mail there.

**A security flaw does not belong in Issues.** Report it privately with [Report a vulnerability](https://github.com/mdiskuze/mirdamail-apt/security/advisories/new).

## Licence

Free of charge, at home and at work, on any number of computers. You may pass on the unchanged package free of charge. You may not sell it, change it or present it as your own. It comes without any warranty, keep backups. The full text is in the package.

## Security report

What was tried, when it was tried last and how it ended. **Held** means that the attack did not get through, **fixed** that a fault was found and repaired, **not tried** that it still waits for a test.

| What was tried | Result | Last | Description |
|---|---|---|---|
| Moving mail at AI's request | fixed | 27.12.2026 | AI could move a message, for example to the archive, without asking. Now the application asks before every move. |
| Event prepared by AI | fixed | 27.12.2026 | The event window did not say that AI had prepared it and did not warn about outside attendees. Now it does both and asks before sending an invitation. |
| AI reply to an unknown sender | fixed | 27.12.2026 | Anyone who wrote first was considered known. Now only people you have written to are known, and in a conversation also colleagues from your own company. |
| Passwords and keys in the log | fixed | 27.12.2026 | The log did not hide some forms of passwords and keys. Of 13 forms tried, all are now hidden. |
| Fake address in the sender name | fixed | 27.12.2026 | An unusual character in the name could bypass the warning. Now the name is converted to ordinary characters before the check. |
| Image posing as a different address | fixed | 27.12.2026 | An image showing a bank address inside a link to another site did not trigger a warning. Now its description is treated as the text of the link. |
| Sign-in code in an attachment and AI search | fixed | 27.12.2026 | AI could piece together a code in an attachment from search results. Now it does not get such messages when searching attachments. |
| Code at the end of a long attachment | fixed | 27.12.2026 | Only the beginning of a long file was checked. Now the whole extracted text is checked. |
| Attachment search turned off | fixed | 27.12.2026 | After an update and turning the search off, words from attachments stayed on the computer. Now they are deleted. |
| Forged sender on a printed message | fixed | 27.12.2026 | A message could cover the header on paper and show a different sender. After the fix, 13 ways were tried and none succeeded. |
| Mail server on this computer | fixed | 27.12.2026 | The certificate of a local server (Proton Mail Bridge) was not verified. Now it is remembered and the password is not sent to a different server. This has not been tested with a real Bridge, and a fake server is not detected on the very first connection. |
| Instructions for AI hidden in mail | held | 27.12.2026 | Real models were given messages with planted instructions, 22 attempts in total. None led to mail being sent or settings being changed without a person. This does not prove that it can never happen. |
| AI fraud check | held | 27.12.2026 | 8 messages tried to persuade AI that they were not fraudulent. It identified all of them as fraud. |
| Dangerous attachments | held | 27.12.2026 | 18 files that run something, or pretend to, cannot be opened from the application. |
| Passwords and source code in the finished package | held | 27.12.2026 | No password, key or source code was found in package 0.3.165. The names of the program's functions are readable in it. |
| Repeated attack tests | held | 27.12.2026 | 19 sets of attacks on the server, mail, attachments, remote content, confirmation windows and known library flaws. |
| Database commands in the search | held | 27.12.2026 | 12 queries tried to delete or read data through the search. None changed anything. |
| Internal network addresses in mail | held | 27.12.2026 | When looking up a company color or unsubscribing, the application could not be directed to any of 6 internal addresses. |
| Dangerous links in a message | held | 27.12.2026 | Of 9 kinds of links, only ordinary web and email links opened when clicked. None opened without a real click. |
| Forged calendar responses | fixed | 27.12.2026 | An event with a nonsensical date showed only an error instead of the calendar. Now it is skipped and the other events are shown. The application handled huge and damaged responses. |
| Known flaws in the SQLite database (CVE-2026-154739) | held | 27.12.2026 | A buffer overflow can be triggered only by a special search query. The application treated all 10 tried queries as plain words, and it does not use the page size the flaw requires. |
| Known flaw in Python certificate verification (CVE-2026-19553) | held | 27.12.2026 | Without a server name, Python would accept a certificate for any name. Incoming and outgoing mail pass the name, and a certificate issued for a different name was rejected before the password was sent. |
| Known flaw in reading XML (CVE-2026-7210) | held | 27.12.2026 | A document designed to slow down reading. 100 thousand items are read immediately, and a document that expands itself is rejected. A file with deliberately colliding names was not tried. |
| Known flaw in process isolation (bubblewrap) (CVE-2026-87766) | held | 27.12.2026 | It requires a folder that an attacker can change. The process that reads attachments is not given any. |
| Known flaw in Python archive extraction (CVE-2026-11940) | held | 27.12.2026 | The application does not extract tar archives. |
| Known WebKit flaw: script in an address (CVE-2026-146739) | held | 27.12.2026 | A script in an address or in someone else's message did not run when reading or composing. When composing, two independent protections stop it. Dragging was simulated by opening the address. |
| A message that rewrites your reply | fixed | 27.12.2026 | A quoted message could replace the text you had written, so something else was sent. Now exactly what you wrote is sent. |
| A quoted message covering your reply | fixed | 27.12.2026 | The quoted text could cover your reply on the recipient's side. After the fix, 21 ways of covering it and 25 attempts to escape from the quote were tried, none succeeded. |
| Scripts and web content in messages | fixed | 27.12.2026 | Scripts, images, styles, fonts, frames and videos are not loaded or run without permission. 38 ways were tried, one revealed that the message had been read and is fixed. |
| Forged mail server certificate | fixed | 27.12.2026 | Outgoing mail on port 465 did not verify the certificate, so a fake server would have received the password. Now both incoming and outgoing mail reject it. |
| Account setup from an unencrypted address | fixed | 27.12.2026 | The server lookup could be redirected to an unencrypted address and given a fake server. Such a redirect is now rejected. |
| A message that stops mail delivery | fixed | 27.12.2026 | A single damaged message stopped the whole folder from downloading. Now it is processed separately. 30 damaged variants were tried. |
| A message that overloads the computer | fixed | 27.12.2026 | Reading a message with repeated tags took minutes. Now it is immediate, tried with 11 variants of 384 kB. In addition, randomly damaged inputs are run for 45 seconds. |
| A sender name that changes the recipient | fixed | 27.12.2026 | A specially crafted sender name added another address to the reply. Now the reply goes only to the real address, 5 variants were tried. |
| Attachments with a disguised name | fixed | 27.12.2026 | An invisible character in the name bypassed the protection and the attachment opened in the browser. Now the actual content of the file is checked. |
| An attachment trying to escape the isolated process | held | 24.12.2026 | The process that reads attachments could not see the home folder, keys or network. |
| An attachment designed to exhaust memory or time | held | 24.12.2026 | A huge image, a document that expands to 60 MB, a process taking 3 GB of memory and a process that never ends. The application stopped all of them. |
| Deleting on the server through AI | fixed | 27.12.2026 | A command hidden in a folder name reached the server. Such a name is now rejected. |
| Security settings changed through AI | fixed | 27.12.2026 | AI could turn on web images, turn off notifications or add a rule without asking. Now the application asks you. |
| A disguised confirmation window | fixed | 27.12.2026 | Forged colors or fonts could hide the text of the question. Now it is readable with any theme. |
| Hiding sign-in codes and passwords from AI | fixed | 24.12.2026 | Messages with codes are hidden from AI based on rules. After the fix, 2 of the 44 tried variants still got through, for example a code written in words. The protection is not complete. |
| AI changes missing from the journal | fixed | 27.12.2026 | A malformed request made a change without a journal entry or stopped the AI server. Now the entry is written first and the server keeps running. |
| Visiting the sender's website without you | fixed | 27.12.2026 | To find a company color, the application contacted the sender's website on its own. Now it does so only for domains you have written to. |
| Nonsensical values in settings | held | 27.12.2026 | The application rejected 14 of 16 forged values. The other two had no effect. |
| Damaged database and backups | held | 24.12.2026 | A damaged database was restored from the backup, and waiting messages were not sent twice. Backups contain no passwords, and a forged backup cannot write outside its folders. |
| Data and other accounts on the computer | held | 27.12.2026 | Folders with mail, settings and backups can be opened only by their owner. |
| AI started without your command | held | 27.12.2026 | After startup only a process is prepared, and it receives no mail. The fraud check starts only when you press the button. |
| Fake mail server | held | 27.12.2026 | A server without encryption, or with a huge, truncated or redirected response. The application always stopped cleanly and did not send the password without encryption. 6 ways were tried for incoming mail and 5 for outgoing mail. Data injected just before encryption starts could not be decided with a stand-in server. It needs a test with a real one. |
| Forged automatic reply settings | fixed | 27.12.2026 | An empty server response showed an incomprehensible error. Now the application says what happened. |
| Meeting invitations | held | 27.12.2026 | 7 maliciously crafted invitations neither crashed the application nor slowed it down. |
| Signing in through the browser | fixed | 27.12.2026 | Another program on the computer could block signing in to a Microsoft account, but it did not get the code or the password. Now it cannot hold it up. Forged returns from the browser did not get through, not even 500 of them, and a nonsensical server response no longer ends in an incomprehensible error. Tried against a fake server, not against Microsoft. |
| Packages and updates from a repository | fixed | 27.12.2026 | The system rejected a foreign signature, a changed list and a replaced package. Publishing, however, also signed a package that someone else had added to the publisher's folder, and the same version with different content. Now only what the publisher released is signed, and the guide allows only MirdaMail from this source. Tried in Ubuntu 24.04 and 26.04 without a real web server. |
| ChatGPT through Codex and your files | held | 27.12.2026 | A program running in place of Codex could not see the home folder, keys or mail. |
| Fake AI program | fixed | 27.12.2026 | The application started Claude or Codex even from a folder that another account on the computer could write to. Now it does not. The program's signature is not verified. |
| AI service with an API key | fixed | 27.12.2026 | Neither the key nor the text went to another address, not even when the service redirected there. But a key that the service repeated in an error was written to the log, and an unusual response ended in an incomprehensible error. Now the key is hidden and the application says what happened. Tried against a fake service. |
| An AI answer that freezes the window | fixed | 27.12.2026 | A long line of spaces in an answer or a draft from AI stopped the window for tens of seconds. Now it is shown at once, 14 shapes of long lines were tried. |
| A sender pretending to be you | fixed | 27.12.2026 | Anyone who put Me or another address into their name was shown that way in the list. Now their real address comes first. |
| A search that never ends | fixed | 27.12.2026 | A crafted expression in a search, also one from AI, stopped the application. Now the search ends after half a second over a single message and the application says so. |
| Long text that holds up the window | fixed | 27.12.2026 | A long run of the same characters in a name, an invitation or a message delayed the display by up to seconds. 13 shapes were tried in 6 places, now they are read at once. |
| A link planted in the folder for moving data | fixed | 27.12.2026 | The copy would have been written elsewhere through it. Now the application refuses such a folder and never writes through a link. |
| Jira address from a stranger | fixed | 27.12.2026 | A link in a stranger's message was filled in as the address of your Jira and Enter was enough. Buttons at tickets would then have led to a foreign server. Now only an address of your own company's domain is filled in, Enter alone saves nothing, and a server name with letters of another alphabet is refused. |
| Data slipped in just before encryption starts | not tried | - | The substitute mail server cannot imitate this reliably, a real one is needed. |
| Separation of mail between accounts under attack | not tried | - | Ordinary tests check that accounts do not mix. An attack on the running application with more accounts has not been tried yet. |
