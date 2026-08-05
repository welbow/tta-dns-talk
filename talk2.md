---
marp: true
title: DNS - Part Deux - Troubleshooting DNS
theme: rose-pine-moon
paginate: true

---

<!-- markdownlint-disable MD009 -->
<!-- markdownlint-disable MD012 -->
<!-- markdownlint-disable MD025 -->
<!-- markdownlint-disable MD034 -->
<!-- markdownlint-disable MD036 -->
<!-- markdownlint-disable MD045 -->
<!-- markdownlint-disable MD047 -->
# **DNS! Part Deux**

## Troubleshooting DNS

The tools, the failure modes, and why it's *always* DNS

**Jason Wellband**
*welbow - <https://github.com/welbow/>*

---

# **Where We Left Off**

From Part 1, the pieces we'll be poking at:

* **Recursive resolver** — does the legwork for you and caches the results
* **Authoritative server** — holds the real answer for a domain
* **TTL** — how long everyone else is allowed to keep using an old answer
* **Record types** — A, CNAME, MX, NS, TXT, SOA

Troubleshooting DNS is mostly figuring out **which of these is not behaving**

---

# **Step Zero: Is It Actually DNS?**

Before you touch a DNS tool, prove the problem is name resolution

``` text
ping 1.1.1.1              # is the network up at all?
ping example.com          # does the name resolve?

curl -v --resolve example.com:443:93.184.216.34 https://example.com
```

* `--resolve` swaps out **only** the DNS step — same URL, same certificate check
* Name fails, IP works → **DNS problem**
* Both fail → routing, firewall, or the service is actually down
* Both work but the app fails → not DNS, no matter what the app says

*Half of "DNS problems" die right here*

---

# **The Toolkit**

| Tool | Platform | What It's Good For |
| ------ | ---------- | -------------------- |
| **dig** | Linux/Mac (Windows via BIND tools) | The real answer, full detail |
| **Resolve-DnsName** | Windows PowerShell | dig-equivalent |
| **nslookup** | Everywhere | Always available, least detail |
| **host** | Linux/Mac | Quick one-liner lookups |
| **resolvectl** | Linux (systemd) | What resolver is actually configured |
| **scutil --dns** | Mac | Same, for macOS |

---

# **dig — Anatomy of a Query**

``` text
dig @1.1.1.1 www.example.com A
     |         |             |
     |         |             +-------- record type
     |         +---------------------- name to look up
     +-------------------------------- server to ask
```

Flags worth memorizing:

* `+short` — just the answer, nothing else
* `+trace` — walk the hierarchy from the root yourself
* `+norecurse` — ask a cache what it has *without* making it go fetch
* `dig -x 93.184.216.34` — reverse lookup (PTR)

---

# **Reading a dig Response**

``` text
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 4531
;; flags: qr rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1

;; QUESTION SECTION:
;www.example.com.        IN  A

;; ANSWER SECTION:
www.example.com. 3512 IN A 93.184.216.34
```

* **status** — did the query succeed? (next slide)
* **flags** — `aa` = authoritative answer, `rd` = recursion desired, `ra` = recursion available, `ad` = DNSSEC-validated
* **TTL** (`3512`) — a number *below* the zone's configured TTL means you got a **cached** answer, and it tells you how long until it expires

---

# **Status Codes — and NOERROR Isn't Always Good**

| Status | Meaning | Usual Cause |
| -------- | --------- | ------------- |
| **NOERROR** | Query succeeded | ...maybe. See below |
| **NXDOMAIN** | Name does not exist | Typo, missing record, internal-only name |
| **SERVFAIL** | Server broke or refused to answer | DNSSEC failure, broken delegation, upstream dead |
| **REFUSED** | Server won't talk to you | Not your resolver, ACL blocking you |

**NOERROR with `ANSWER: 0`** is *NODATA* — the name exists, but not with the type you asked for

* Classic: `dig example.com MX` on a domain that doesn't receive email

---

# **Who Are You Actually Asking?**

The answer you get depends entirely on which resolver you hit

``` text
resolvectl status              # Linux/systemd — per-interface resolvers
cat /etc/resolv.conf           # often just points at 127.0.0.53
scutil --dns                   # macOS
Get-DnsClientServerAddress     # Windows
```

* Multiple interfaces (Wi-Fi + VPN + Docker) each get their own resolver
* Compare against a known-good public resolver:

``` text
dig @1.1.1.1 example.com   vs   dig example.com
```

*Different answers = your resolver is the problem, not the domain*

---

# **Most Layers Have a Cache**

Multiple layers cache, and they all expire independently

* Browser → OS stub resolver → local resolver → upstream recursive resolver
* Not every layer exists on every machine — a plain Linux box with no `systemd-resolved`, `dnsmasq`, or `nscd` has **no local cache at all**

``` text
ipconfig /flushdns                      # Windows
sudo resolvectl flush-caches            # Linux/systemd
sudo dscacheutil -flushcache            # macOS
  sudo killall -HUP mDNSResponder       # ...and this too
```

* `ipconfig /displaydns` on Windows shows what's cached right now

---

# **The Caches You Can't Flush**

* You can only clear the caches **you control** — the rest of the world still has the old record until its TTL runs out
* This is "propagation," and it's why you drop TTLs *before* a change, not after
* **Negative answers cache too** — how long an NXDOMAIN sticks is set by the last field of the zone's **SOA**, not by the record you're waiting on
  * Look up a name *before* you create it and it stays "missing" until that timer runs out — lower it ahead of a migration, if your DNS host lets you edit the SOA

---

# **Search Domains and the Trailing Dot**

``` text
dig server1          # might become server1.corp.example.com
dig server1.         # asks for exactly "server1" at the root
```

* Your DHCP or VPN hands you a **search domain list** that gets appended to short names
* It arrives with your resolver settings — check both in the same place
* Symptom: the same short name works on the LAN and fails on VPN, because the search list changed underneath you
* **Always test with the fully qualified name** to take search domains out of the picture

---

# **The hosts File and Resolution Order**

* `C:\Windows\System32\drivers\etc\hosts` / `/etc/hosts` still wins before DNS
* On Linux, `/etc/nsswitch.conf` decides the order: `hosts: files dns`
* The dead giveaway: **`ping` and `dig` disagree**
  * `dig` talks straight to a DNS server
  * `ping`, browsers, and apps go through the OS resolver, hosts file included

*Someone added a hosts entry to test something in 2019 and never took it out. It happens constantly.*

---

# **Split Horizon: Same Name, Two Answers**

* Some networks deliberately answer the **same name differently** inside and outside
  * `git.example.com` → `10.0.5.20` at the office, public address or NXDOMAIN anywhere else
  * Others run an **internal-only namespace** — `wiki.example.internal` answers at the office and nowhere else
* On a split-tunnel VPN your machine may send the query to your **home ISP** instead of the corporate resolver — the tunnel is up and routing fine, but the name still comes back wrong

``` text
dig @<corporate-resolver> git.example.com    # what work says
dig @1.1.1.1 git.example.com                 # what the world says
```

---

# **The Browser May Not Be Using Your Resolver**

* Firefox and Chrome can use **DNS over HTTPS (DoH)**, bypassing the OS entirely
* Symptom: `dig` and `nslookup` return the correct answer, the browser still doesn't load the site
* Hits hardest with Pi-hole, internal-only names, and split-horizon setups

Where to look:

* `chrome://net-internals/#dns` — Chrome's own cache, with a clear button
* Firefox: `about:config` → `network.trr.mode`
* Browsers also keep their own cache independent of the OS

---

# **Port 53, Captive Portals, and Hijacking**

* DNS runs on **UDP/53**, falling back to **TCP/53** for large responses
* Hotel and airport Wi-Fi intercept *all* port 53 traffic to force you through their portal

``` text
dig @1.1.1.1 example.com                       # baseline — UDP, the default
dig +tcp @1.1.1.1 example.com                  # is TCP/53 blocked?
dig @1.1.1.1 thisdomaindoesnotexist12345.com   # should be NXDOMAIN
```

* **TCP/53 blocked** is the classic old-firewall config — it breaks only *large* responses, so most names resolve fine while DNSSEC-signed zones and long TXT records (email signing keys!) fail
* If a garbage domain returns an IP address, your resolver is misconfigured — or its operator is rewriting NXDOMAIN on purpose

---

# **Scenario: "The Internet Is Down for Me"**

Everyone else is fine. Walk it:

1. `ping 1.1.1.1` → works, so the network is up
2. `dig example.com` → times out
3. Check your configured resolver → `192.168.1.1`, the router
4. `dig @1.1.1.1 example.com` → instant, correct answer

**Diagnosis:** the local resolver is dead or unreachable

* Router rebooted into a bad state, Pi-hole's upstream is down, or the DHCP lease handed out a stale resolver
* Pointing at `1.1.1.1` "fixes" it — but that's a workaround, not the fix

---

# **Scenario: "Email to Us Bounces"**

The website loads fine, so DNS "works," right?

*Read the bounce — it names the record:* `Name service error for name=example.com type=MX`

``` text
dig example.com MX +short        # is there an MX at all?
dig mail.example.com A +short    # does the MX target resolve?
```

* An MX must name a **hostname with an A record** — never an IP, never a CNAME
* No MX at all? Senders fall back to the domain's A record — no A either, and it bounces
* **You won't see any of this** — the bounce goes to whoever tried to email you

---

# **Bonus: Your Own Domain, Three Different Companies**

When you host a domain, the confusion is usually organizational, not technical

* **Registrar** — who you pay for the name (sets the NS records at the TLD)
* **DNS host** — whose authoritative servers actually answer queries
* **Web/mail host** — whose IP addresses the records point at

*These are sometimes three different vendors, and the person on the phone only controls one of them*

The question to ask first: **which nameservers are authoritative right now?**

``` text
dig example.com NS +short
```

---

# **Following the Delegation**

`dig +trace` walks the chain from the root — watch for the step where it breaks

``` text
dig +trace www.example.com

dig @a.gtld-servers.net example.com NS     # what .com hands out
dig @ns1.yourhost.com example.com NS       # what your zone says
```

* The parent's reply is a **referral** — it lands in AUTHORITY, not ANSWER
* A mismatch is a **lame delegation** — "it works for me but not for customers"
* Query every listed nameserver; a stale secondary is wrong only some of the time

---

# **Migration Gotchas**

* **Lower your TTLs first** — a day *before* the move, not during it
* **Recreate every record at the new provider** — anything you miss just disappears, and the site still loading hides it
* **CNAME at the domain apex** is illegal — use your provider's ALIAS/ANAME flattening
* Check the **registrar's** NS list, not just the zone's — they're set in two places and can disagree

*"It works when I query the new server directly" means the zone is right and the delegation is wrong*

---

# **The Checklist**

1. Does the **IP** work? If not, it isn't DNS
2. What **status** comes back — NXDOMAIN, SERVFAIL, or NOERROR/NODATA?
3. Which **resolver** are you asking, and does a public one agree?
4. Is the answer **cached**? Check the TTL, then flush
5. Are you sending an **FQDN**, or letting search domains guess?
6. Do `ping` and `dig` agree? If not, look at the **hosts file**
7. Is the **browser** doing its own thing?
8. For your own domains — is the **delegation** correct?

---

# **Another Haiku**

Cache gives an answer

The record changed hours ago

Time to live, indeed

---

# **Questions?**

I'll be available after the talk or on the AugustaDev Discord
