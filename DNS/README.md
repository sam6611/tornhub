

https://github.com/user-attachments/assets/71881868-c796-4088-8396-0d78c8791292

[README (3).md](https://github.com/user-attachments/files/35829692/README.3.md)

# 🌐 DNS – Domain Name System

A concise learning repository covering how DNS translates human-readable domain names into IP addresses, how DNS records work, and how to troubleshoot name-resolution issues using Linux tools.

## 🏗️ DNS Resolution Architecture

The diagram below shows the lookup flow for `www.netflix.com`, from the user's browser and recursive resolver through the DNS hierarchy.

![DNS Resolution Architecture](images/dns-resolution-architecture.png)

> **Note:** `203.0.113.42` is an illustrative documentation IP address, not Netflix's actual IP address.

## 🔄 How DNS Resolution Works

1. **User query:** The browser/operating system needs the IP address for `www.netflix.com`.
2. **Recursive resolver:** The configured DNS resolver checks its cache. If it has no valid cached answer, it starts a lookup.
3. **Root server:** The resolver asks a DNS root server where to find the `.com` TLD servers.
4. **TLD server:** The resolver asks a `.com` TLD server for the authoritative nameservers for `netflix.com`.
5. **Authoritative nameserver:** The resolver asks the domain's authoritative nameserver for the requested record.
6. **DNS response:** The authoritative server returns the requested DNS answer (for example, an A record).
7. **Resolver response:** The recursive resolver returns the answer to the user's device and may cache it according to its TTL.
8. **Connection:** The browser can use the returned IP address to connect to the website.

*The numbered flow is a simplified recursive DNS lookup. A resolver may answer from cache and skip some or all upstream queries.*

## 🧩 Main DNS Components

| Component | Responsibility |
|---|---|
| **Stub resolver** | Client-side resolver on the user's device; sends DNS queries to a recursive resolver. |
| **Recursive resolver** | Finds the answer on the client's behalf and caches responses. |
| **Root server** | Directs the resolver to the relevant top-level domain (TLD) servers. |
| **TLD server** | Directs the resolver to the domain's authoritative nameservers. |
| **Authoritative nameserver** | Stores and returns DNS records for its zones. |

## 📚 Common DNS Records

| Record | Purpose |
|---|---|
| **A** | Maps a hostname to an IPv4 address. |
| **AAAA** | Maps a hostname to an IPv6 address. |
| **CNAME** | Creates an alias from one hostname to another hostname. |
| **MX** | Specifies mail servers for a domain. |
| **NS** | Identifies the authoritative nameservers for a domain. |
| **TXT** | Stores text data, often used for domain verification and email policies. |

## 🔌 DNS Ports and Protocols

- **UDP port 53:** Used for most standard DNS queries.
- **TCP port 53:** Used when a response requires TCP and for operations such as zone transfers.

## 🧪 Useful Linux DNS Commands

```bash
# Query a domain using the system's configured resolver
nslookup example.com

# Display detailed DNS response information
dig example.com

# Query specific record types
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
dig example.com TXT

# Query a specific DNS resolver
dig @8.8.8.8 example.com

# Display the resolver configuration (Linux)
cat /etc/resolv.conf
```

## 🧠 Key Concepts to Remember

- DNS is a **distributed, hierarchical naming system**.
- A recursive resolver performs lookups for clients; authoritative nameservers provide records for their zones.
- DNS responses can be cached. **TTL (Time to Live)** controls how long a cached record may be retained.
- DNS maps names to records; it does not itself establish the application's HTTP or HTTPS connection.

## 📂 Repository Structure

```text
DNS-Notes/
├── README.md
├── images/
│   └── dns-resolution-architecture.png
├── notes/
│   ├── dns-basics.md
│   ├── dns-records.md
│   └── dns-commands.md
└── videos/
    └── (optional demonstrations)
```

## ✅ Learning Checklist

- [ ] Explain recursive and authoritative DNS.
- [ ] Trace a lookup through Root → TLD → Authoritative nameserver.
- [ ] Identify common DNS record types.
- [ ] Explain caching and TTL.
- [ ] Use `dig` and `nslookup` to troubleshoot DNS.

---

**Learning workflow:** Understand → Trace the flow → Run commands → Troubleshoot → Revise
