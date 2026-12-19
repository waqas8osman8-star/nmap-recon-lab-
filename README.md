# Network Reconnaissance Lab

This was a reconnaissance lab from my cybersecurity coursework in September
2025, done on a school Kali Linux VM against an authorized lab network.

The goal was to find what was alive on the network and what services each
host was running, using Nmap.

## What I did

First I checked the routing table to figure out which network I was on.
That gave me the lab subnet, 10.1.128.0/20.

Then I scanned the whole subnet with Nmap:

```
nmap 10.1.128.0/20
```

The scan covered 4,096 addresses and found 6 hosts up. I documented the
live hosts and what each one exposed:

- 10.1.131.167 was the busiest host, with FTP (21), SSH (22), HTTP (80),
  SMB (445), IPP printing (631), MySQL (3306), an HTTP proxy (8080), and
  intermapper (8181) open.
- 10.1.129.176 had SSH (22), DNS (53), and RDP (3389) open.
- 10.1.128.2 had DNS (53) open.
- 10.1.133.198 and 10.1.142.249 were up but showed no open ports in the
  top 1000, which usually means a firewall or filtered ports.

I also saved the scan output to a file so I could review it after:

```
nmap 10.1.128.0/20 | tee ~/nmap_output
cat ~/nmap_output
```

I ran the scan more than once and compared the outputs to make sure the
results were consistent.

## What I learned

Recon is mostly patience and note-taking. The scan itself takes seconds,
the work is reading the output properly: which hosts exist, which ports are
open versus filtered versus closed, and what each open service could mean
for an attacker. A host with FTP, MySQL, and SMB all exposed is a very
different risk than a host with nothing open.

Only scan networks you own or have written permission to test. This was an
authorized school lab network.

## Evidence

Screenshots from my lab document, in the order I took them.

![Lab screenshot 1](evidence/lab-screenshot-1.png)

![Lab screenshot 2](evidence/lab-screenshot-2.png)

![Lab screenshot 3](evidence/lab-screenshot-3.png)

![Lab screenshot 4](evidence/lab-screenshot-4.png)

![Lab screenshot 5](evidence/lab-screenshot-5.png)
