
## 🌐 DNS Architecture & Practical Demo

<table>
<tr>
<td width="50%" align="center">
<strong>DNS Resolution Architecture</strong>
<br><br>
<img src="https://github.com/user-attachments/assets/78c869c3-c6db-4cce-9fca-54d87b4ca05d"
     width="100%"
     alt="DNS Architecture">
</td>

<td width="50%" align="center">
<strong>DNS Practical Demonstration</strong>
<br><br>
<video src="https://github.com/user-attachments/assets/71881868-c796-4088-8396-0d78c8791292" controls>
<a href="https://github.com/user-attachments/assets/71881868-c796-4088-8396-0d78c8791292">Watch DNS Demo</a>
</video>
</td>
</tr>
</table>




## 🔄 How DNS Resolution Works

1. **User Query:** The browser or operating system requests the IP address of `www.netflix.com`.
2. **Recursive Resolver:** Checks its DNS cache. If no valid answer exists, it starts the lookup.
3. **Root Server:** Directs the resolver to the `.com` TLD servers.
4. **TLD Server:** Provides the authoritative nameservers for `netflix.com`.
5. **Authoritative Nameserver:** Returns the requested DNS record.
6. **DNS Response:** The authoritative server provides the requested IP address or other DNS record.
7. **Resolver Response:** Returns the answer to the user's device and caches it according to TTL.
8. **Connection:** The browser uses the resolved IP address to connect to the website.

*Note: This is a simplified recursive DNS lookup. Cached responses can eliminate the need for upstream queries.*

## 🧩 Main DNS Components

| Component | Responsibility |
|---|---|
| **Stub Resolver** | Client-side resolver that sends DNS queries to a recursive resolver. |
| **Recursive Resolver** | Performs DNS lookups on behalf of clients and caches responses. |
| **Root Server** | Directs queries to the appropriate TLD servers. |
| **TLD Server** | Directs queries to authoritative nameservers. |
| **Authoritative Nameserver** | Stores and returns DNS records for its zones. |

## 📚 Common DNS Records

| Record | Purpose |
|---|---|
| **A** | Maps a hostname to an IPv4 address. |
| **AAAA** | Maps a hostname to an IPv6 address. |
| **CNAME** | Creates an alias for another hostname. |
| **MX** | Specifies mail servers for a domain. |
| **NS** | Identifies authoritative nameservers. |
| **TXT** | Stores text information for verification and email policies. |

## 🔌 DNS Ports and Protocols

- **UDP Port 53:** Used for most standard DNS queries.
- **TCP Port 53:** Used for DNS responses requiring TCP and operations such as zone transfers.

## 🧪 Useful Linux DNS Commands

```bash
# Query a domain
nslookup example.com

# Detailed DNS information
dig example.com

# Query specific record types
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
dig example.com TXT

# Query a specific DNS resolver
dig @8.8.8.8 example.com

# Check DNS resolver configuration
cat /etc/resolv.conf
```

## 🧠 Key Concepts to Remember

- DNS is a distributed and hierarchical naming system.
- Recursive resolvers perform lookups on behalf of clients.
- Authoritative nameservers provide DNS records for their zones.
- **TTL (Time to Live)** determines how long a DNS response can be cached.
- DNS resolves domain names; HTTP/HTTPS handles application communication.

## 📂 Repository Structure

```text
tornhub/
└── DNS/
    ├── README.md
    ├── DNS Domain Resolution Flow Infographic.png
    └── Video-54059 (1).mp4
```

## ✅ Learning Checklist

- [ ] Understand DNS architecture.
- [ ] Explain recursive and authoritative DNS.
- [ ] Understand Root → TLD → Authoritative resolution.
- [ ] Identify common DNS record types.
- [ ] Understand DNS caching and TTL.
- [ ] Practice `dig` and `nslookup`.
- [ ] Troubleshoot DNS resolution issues.

---

**Learning Workflow:** Understand → Trace → Implement → Troubleshoot → Revise
