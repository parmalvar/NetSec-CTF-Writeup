# Network Security CTF Writeup

Course project for **Data and Network Security** (CE36432), Isfahan University of Technology, Fall 2025, Dr. Fanian.

The course project was a Mazapa CTF on a closed lab network (`mazapa.ir`). Students received login mail, joined the contest infrastructure, and had to recover flags of the form `MAZAPA_…`. A sanity check was required for everyone. Of the six scored challenges, four solves plus writeups were enough for full credit; extra solves counted as bonus. This repo is the submitted writeup of that lab, not a guide for attacking systems you do not own.

## What the project covered

The network was a small multi-host environment. Challenges were grouped by stage of a kill chain:

- **Sanity check** — get onto the lab network and recover the first flag fragment from a hosts-file puzzle so name resolution for the rest of the contest works.
- **Website (initial access)** — inspect the HTTP service, follow how the app gates the login page, and recover credentials from an exposed data store. The login check was broken by PHP type juggling (a “magic hash” comparison).
- **Mail server (initial access)** — identify the mail stack as Zimbra and use a known XXE bug (CVE-2019-9670) to get a shell and read the flag. After that, the mailbox became the main source of material for later hosts.
- **VPN (initial access)** — pull a VPN client archive out of mail, recover the config, join the VPN, and keep access over SSH.
- **PC3 (lateral movement)** — abuse a file the mail server was meant to deliver so that a later host called back into the lab network.
- **PC2 (lateral movement)** — recover a user key from mail, break a weak RSA key with Wiener’s attack, then reach PC2 through an SSH tunnel that used the VPN host as a jump.

The writeup walks through each of those hosts in order, with screenshots, and notes how access was kept (SSH authorized keys) once a shell was available. Privilege-escalation on the project-management host was in the assignment list; the submitted PDF focuses on the chain above.

## Files

- `Assignment.pdf` — project brief (challenge list and grading)
- `Writeup.pdf` — submitted writeup
