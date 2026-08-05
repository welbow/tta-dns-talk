---
marp: true
title: DNS - Part 1 - What Is DNS?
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
# **DNS - Part 1**

## What Is DNS?

A (brief) history and how your computer knows where everything is

**Jason Wellband**
*welbow - <https://github.com/welbow/>*

---

# **Computers Talk in Numbers**

* At the network level, computers identify each other by **IP address** — a numeric address like `93.184.216.34`
* Humans are bad at remembering numbers; we remember names
* DNS is the **translation layer** between the names humans use and the numbers computers use
* Every time you use a URL or hostname, something has to convert that name into an IP address before your computer can connect to it

---

# **Why Should I Care?**

* Nearly every computer talks to others
* DNS is almost always required for this to work
* Technical people can avoid footguns by understanding how this works
* Even non-technical people working in technical spaces (e.g. sales) can be involved in supporting DNS for their customers

---

# **The Internet Before DNS**

* The internet started as **ARPANET** in the late 1960s — a small network of university and government computers
* Every computer on the network needed to know the name and address of every other computer
* Solution: a single text file called **HOSTS.TXT**
* Maintained at the **Stanford Research Institute (SRI)**
* Every system administrator had to manually download the latest copy to update their machine

---

# **HOSTS.TXT**

* Mapped hostnames to IP addresses

``` text
# Example from the era
39.13.10.0      SRI-NIC
10.2.0.8        MIT-MULTICS
10.0.0.77       USC-ISIF
```

* If your hostname wasn't in the file, nobody could reach you by name
* If a new machine was added to the network, everyone had to re-download the file
* Lives on as `/etc/hosts` on Linux/Mac and `C:\Windows\System32\drivers\etc\hosts` on Windows

---

# **This Didn't Scale**

* ARPANET grew from a handful of machines to hundreds
* SRI couldn't keep up with the flood of update requests
* Every update meant every admin downloading a new copy before they saw the changes
* Name conflicts meant two admins could pick the same hostname

*Something had to change*

---

# **Enter Paul Mockapetris**

* In **1983**, Paul Mockapetris published **RFC 882** and **RFC 883**
* These defined the **Domain Name System (DNS)**
* Key ideas:
  * Distribute the database — no single file, no single server
  * Delegate authority — each organization manages its own names
  * Automate lookups — software handles queries, not humans
* The updated spec — **RFC 1034** and **RFC 1035** (1987) — is still the foundation today

---

# **The Big Idea: A Hierarchy**

DNS organizes names into a tree

``` text
                        . (root)
                       / \
                     com  org  net  uk ...
                    /   \
               google   amazon
              /      \
           www       mail
```

* The **root** is at the top (an invisible dot at the end of every domain/hostname)
* **Top-Level Domains (TLDs)**: com, org, net, uk, gov...
* **Second-level domains**: google.com, amazon.com
* **Subdomains/hostnames**: www.google.com, mail.google.com

---

# **How a DNS Lookup Works**

You type `www.example.com` in your browser - what happens?

1. Your computer checks its **local cache** — have I looked this up recently?
2. If not, it asks your **Recursive Resolver** (usually your ISP or router)
3. The resolver checks its cache, and if needed, asks a **Root Name Server** — *"who knows about .com?"*
4. Root says — *"ask the .com TLD servers"*
5. Resolver asks the **.com TLD server** — *"who knows about example.com?"*
6. TLD says — *"ask Example's name servers"*
7. Resolver asks **Example's authoritative server** — *"what is www.example.com?"*
8. Gets the answer, returns it to your computer

---

| Role | What It Does | Example |
| ------ | ------------- | --------- |
| **Recursive Resolver** | Does the legwork on your behalf | Your ISP, Your Pi-Hole, 1.1.1.1, 8.8.8.8 |
| **Root Name Server** | Knows where all TLD servers are | 13 clusters worldwide - [a–m].root-servers.net |
| **TLD Name Server** | Knows authoritative servers for its TLD | Verisign runs .com and .net |
| **Authoritative Server** | Has the actual answer for a domain | Your registrar or hosting provider |

---

# **Caching and TTL**

* Doing that full lookup every time would be slow
* Every DNS answer includes a **TTL (Time To Live)** — a number of seconds
* Resolvers and clients **cache** the answer for that long
* `example.com` might have a TTL of 3600 (1 hour)
* Once cached, your computer skips lookups for that record until the cache entry expires
* This is why DNS changes can take time to "propagate"

---

# **DNS Record Types**

| Record | Purpose | Example |
| -------- | --------- | --------- |
| **A** | Hostname → IPv4 address | `www` → `93.184.216.34` |
| **CNAME** | Alias to another hostname | `blog` → `sites.example.com` |
| **MX** | Mail servers for a domain | `example.com` mail → `mail.example.com` |
| **NS** | Authoritative name servers | `example.com` NS → `ns1.example.com` |
| **SOA** | Start of Authority | |
| **TXT** | Arbitrary text (SPF, verification, etc.) | `"v=spf1 include:..."` |

---

# **A Records in Practice**

``` text
example.com.      3600  IN  A  93.184.216.34
www.example.com.  3600  IN  A  93.184.216.34
```

* The trailing dot on the domain name indicates the root — it's always there, usually hidden
* TTL is specified for each record, in this case 3600
* If a record is missing the TTL, the default TTL from the SOA record is used
* `IN` means "Internet class" — there are others - e.g. CH for CHAOS - only used for DNS server diagnostics
* One hostname can have **multiple A records** (load balancing, semi-redundancy)

---

# **CNAME Records in Practice**

``` text
blog.example.com.  3600  IN  CNAME  sites.google.com.
```

* A CNAME is an **alias** — it points to another name, not an IP
* The resolver follows the chain until it finds an A record
* You **cannot** use a CNAME on the root of a domain or for a name that has other record types
* Common uses: pointing a subdomain to a cloud hosting provider or having only one A record for multiple names

---

# **MX Records in Practice**

``` text
example.com.  3600  IN  MX  10  mail1.example.com.
example.com.  3600  IN  MX  20  mail2.example.com.
```

* MX records tell other mail servers where to deliver email for your domain
* The number is a **priority** — lower number = preferred
* This is how email to `you@example.com` reaches the right mail server
* Without a valid MX record, email to your domain may not be delivered

---

# **TXT Records — The Swiss Army Knife**

TXT records hold arbitrary text and are used for many purposes:

* **SPF** — tells other mail servers which IPs are allowed to send email for your domain
* **DKIM** — holds a public key used to verify email signatures
* **DMARC** — policy for what to do with email that fails SPF/DKIM
* **Domain verification** — Google, Microsoft, and others ask you to add a TXT record to prove you own a domain

``` text
example.com.  TXT  "v=spf1 include:_spf.google.com ~all"
```

---

# **A Haiku**

It’s not DNS

There’s no way it’s DNS

It was DNS

---

# **Coming Up in Part 2**

**DNS Troubleshooting** — the tools and techniques to diagnose general DNS problems

* DNS command-line toolkit
* Reading DNS responses
* Common failure modes and how to spot them
* Real-world troubleshooting scenarios

---

# **Questions?**

I'll be available after the talk or on the AugustaDev Discord
