# Active Directory Lab: Windows Server 2019 + Windows 10

A home lab I built myself on VMware Workstation (December 2026). It started as a domain controller build and turned into a small company environment called **Nova Tech** on the domain `AHMED.LOCAL`, plus one networking problem I had to diagnose along the way.

The full write-up with every screenshot from the lab is in [AD-Lab-Project-Windows-Server-2019.pdf](AD-Lab-Project-Windows-Server-2019.pdf) (Arabic).

## Environment

| Machine | Name | Role | IP |
|---|---|---|---|
| Windows Server 2019 | SE-1 | Domain Controller + DNS for `AHMED.LOCAL` | 192.168.1.1/24 |
| Windows 10 Pro | pc-1 | Client, DNS pointed at 192.168.1.1 | 192.168.1.11/24 |

Both are virtual machines on VMware Workstation with static IPs (DHCP disabled).

## The problem: the client could not join the domain

`pc-1` failed to join `ahmed.local`, and `nslookup ahmed.local` timed out. The first guess was a broken DNS server, so I worked from the server outward:

1. `nslookup` on the server itself against `127.0.0.1` and `192.168.1.1` resolved the name, and `ipconfig /all` showed the right host name, IP and DNS server. DNS was healthy.
2. From the client, `nslookup` still timed out even though the DNS setting was correct.
3. `Test-NetConnection 192.168.1.1 -port 53` returned `Ping failed with status: DestinationHostUnreachable`, so the problem was reaching the server at all, not DNS.
4. `ping` looked like it succeeded, but the replies came from `192.168.1.11` itself, the client's own address. The summary line said 0% loss; the individual replies told the real story.

**Root cause:** the server's network adapter was on VMware **NAT** and the client's was on **Host-only**. Two separate virtual networks, so the IP settings were correct but the two machines could not see each other.

**Fix:** shut both machines down, create a new LAN segment, and attach both adapters to it. After that `ping AHMED.LOCAL` resolved and replied, which proved both connectivity and name resolution.

## Nova Tech: building the domain

Once the client joined the domain (`Welcome to the ahmed.local domain`), I set up a small company structure:

- **Organizational units:** `IT`, `SALES` and `MARKETING`, with two users in each, plus a group per department with the users inside it.
- **Shared folder with permissions:** `Sales_Data` shared with `sales.group` only, with tightened NTFS permissions, verified from `pc-1` over the network.
- **Group Policy, department scope:** a GPO that blocks Control Panel, linked to the `SALES` OU only, with filtering left at Authenticated Users. Tested with a sales user (blocked) and an IT user (not blocked).
- **Logon message GPO:** title and text set as a computer setting and linked at domain level, because it should appear on every machine.
- **Password reset:** reset a sales user's password with "User must change password at next logon", then signed in as that user and changed it.

## What I learned

- If DNS works on the server but fails from the client, check the network path before touching DNS settings.
- Know the difference between NAT, Host-only and LAN segment in VMware. Both machines have to be on the same virtual network.
- Read the replies from `ping`, not just the summary line.
- Use `Test-NetConnection -port` to test one specific port.
- Link a GPO to the right OU: user settings on the users' OU, computer settings at domain level when they apply to every machine.
- Test every policy with a user from each department before calling it done.

All screenshots in the write-up are from this lab. Nothing here is copied from a course.
