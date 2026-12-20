# Trap catches

Attacker addresses caught by the traps of servers running the HestiaCP kit
(bobcom2/hestiacp, branch mailcraft-sharing): the SSH decoy door, decoy web
paths, bait logins, tripwire ports, the decoy panel login and mail traps.
Nobody with a reason to be there touches a trap.

`trap-catches.txt` holds one IPv4 or IPv6 address per line (lines starting
with `#` are comments). A bot on the publishing server updates it hourly,
only when the addresses change:

- every address the publishing server's own traps ban;
- every address 3 or more kit servers in different networks caught (each a
  member for 7 days and still reporting).

An address leaves when its ban is lifted. Never listed: private addresses,
Cloudflare's, and the big public DNS resolvers.

Use it as a plain IP blocklist, for example in CrowdSec or a firewall:

    https://raw.githubusercontent.com/bobcom2/hestia-trap-catches/main/trap-catches.txt
