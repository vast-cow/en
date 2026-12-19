---
title: "Building Split Horizon DNS with systemd-resolved"
description: "In an environment where Hairpin NAT cannot be used, this is the procedure to implement Split Horizon DNS using only systemd-resolved, so that internal servers can be accessed from within the LAN using their public FQDN. No additional DNS daemon is introduced; only specific FQDNs are resolved to private IPs via /etc/hosts."
pubDatetime: 2026-12-19T15:25:00+09:00
---

## 1. Overview

In network environments where Hairpin NAT (NAT Loopback) is unavailable, Split-Horizon DNS enables LAN clients to access internal servers using their public FQDNs.

This configuration uses the native Linux `systemd-resolved` service as a DNS server without introducing additional DNS daemons such as BIND or dnsmasq.

### Requirements

- Operate systemd-resolved as a DNS server for LAN clients.
- Retain the existing upstream DNS servers by default.
- Override only selected FQDNs with private IP addresses.
- Leave public DNS records unchanged.
- Accept DNS queries over both TCP and UDP port 53.
- Support DNS server distribution to clients through DHCP.

### Required Features

| Configuration directive | Purpose |
|---|---|
| `DNSStubListenerExtra=` | Accept DNS queries on a LAN-facing IP address |
| `ReadEtcHosts=` | Prioritize hostname mappings defined in `/etc/hosts` |
| `DNS=` | Explicitly specify upstream DNS servers when necessary |

systemd v247 or later is required to use `DNSStubListenerExtra=`.

## 2. Network Architecture

The following network configuration is used throughout this guide. Replace the example IP addresses and FQDNs with values appropriate for your environment.

| Component | Configuration |
|---|---|
| LAN subnet | `192.168.1.0/24` |
| Router | `192.168.1.1` |
| Linux DNS server | `192.168.1.10` |
| Web server | `192.168.1.20` |
| NAS | `192.168.1.21` |
| Git server | `192.168.1.22` |
| Public IP address | `203.0.113.10` |
| Public FQDN | `app.example.com` |

### DNS Resolution Architecture

```mermaid
flowchart TD
    subgraph LAN["LAN: 192.168.1.0/24"]
        Client["LAN Client"]
        Resolved["systemd-resolved<br/>192.168.1.10"]
        Decision{"Does the FQDN<br/>exist in hosts?"}
        Hosts["/etc/hosts"]
        Router["Router / Upstream DNS<br/>192.168.1.1"]
        InternalIP["Return Private IP Address"]
        NormalIP["Return Standard DNS Records"]

        Client -->|"DNS TCP/UDP 53"| Resolved
        Resolved --> Decision
        Decision -->|Yes| Hosts
        Decision -->|No| Router
        Hosts --> InternalIP
        Router --> NormalIP
    end

    Router <-->|DNS Queries| Upstream["External DNS Server"]
```

### Bypassing Hairpin NAT

```mermaid
flowchart TD
    subgraph Internet["Internet"]
        ExternalClient["External Client"]
        PublicDNS["Public DNS"]
    end

    subgraph LAN["LAN"]
        InternalClient["Internal Client"]
        LocalDNS["systemd-resolved<br/>192.168.1.10"]
        WebServer["Web Server<br/>192.168.1.20"]
    end

    Router["Router / NAT<br/>203.0.113.10"]

    ExternalClient -.->|"DNS Query"| PublicDNS
    PublicDNS -.->|"203.0.113.10"| ExternalClient
    ExternalClient -->|"HTTPS"| Router
    Router -->|"DNAT"| WebServer

    InternalClient -.->|"DNS Query"| LocalDNS
    LocalDNS -.->|"192.168.1.20"| InternalClient
    InternalClient -->|"Direct HTTPS Connection"| WebServer
```

The same FQDN resolves to different IP addresses depending on which DNS resolver the client uses.

| Query origin | FQDN | DNS response |
|---|---|---|
| Internal LAN | `app.example.com` | `192.168.1.20` |
| Internet | `app.example.com` | `203.0.113.10` |

LAN clients connect directly to the internal server without traversing the router's public IP address, eliminating the need for Hairpin NAT.

## 3. Prerequisites

### 3.1 Check the systemd Version

```bash
systemd --version
```

Ensure that systemd v247 or later is installed.

### 3.2 Check the systemd-resolved Service Status

```bash
systemctl status systemd-resolved
```

If the service is disabled, enable and start it:

```bash
sudo systemctl enable --now systemd-resolved
```

### 3.3 Check the Existing Upstream DNS Configuration

```bash
resolvectl status
```

To display only the configured DNS servers:

```bash
resolvectl dns
```

Example output:

```text
Global:
Link 2 (eth0): 192.168.1.1
```

Verify that the existing upstream DNS configuration is functioning correctly.

The Linux DNS server should also have a stable LAN IP address, configured either statically or through a DHCP reservation.

## 4. Configure systemd-resolved

### 4.1 Create a Drop-in Configuration File

Instead of modifying `/etc/systemd/resolved.conf` directly, create a drop-in configuration file.

```bash
sudo mkdir -p /etc/systemd/resolved.conf.d/

sudoedit /etc/systemd/resolved.conf.d/10-split-dns.conf
```

File path:

`/etc/systemd/resolved.conf.d/10-split-dns.conf`

```ini
[Resolve]
DNSStubListener=yes
DNSStubListenerExtra=192.168.1.10
ReadEtcHosts=yes
```

### 4.2 Configuration Directives

| Directive | Description |
|---|---|
| `DNSStubListener=yes` | Enables the standard local DNS stub listener |
| `DNSStubListenerExtra=192.168.1.10` | Accepts DNS queries on the specified LAN-facing IP address |
| `ReadEtcHosts=yes` | Reads hostname-to-IP mappings from `/etc/hosts` |

When no protocol is explicitly specified, `DNSStubListenerExtra=` listens on both TCP and UDP port 53.

`DNSStubListenerExtra=` can be configured independently of the standard `DNSStubListener=` setting.

### 4.3 Automatically Obtain Upstream DNS Servers (Recommended)

If the existing upstream DNS servers should remain unchanged, there is no need to specify `DNS=`.

systemd-resolved continues to use DNS servers obtained through the existing network configuration.

Common configuration sources include:

- DHCP
- DHCPv6
- IPv6 RA/RDNSS
- NetworkManager
- systemd-networkd
- Existing systemd-resolved configuration

```mermaid
flowchart LR
    DHCP["DHCP / DHCPv6 / RA"]
    Manager["NetworkManager<br/>or systemd-networkd"]
    Resolved["systemd-resolved"]
    Client["LAN Client"]
    DNS["Automatically Configured<br/>Upstream DNS"]

    DHCP -->|"Obtain DNS Configuration"| Manager
    Manager -->|"Apply DNS Configuration"| Resolved
    Client -->|"DNS Query"| Resolved
    Resolved -->|"Standard DNS Query"| DNS
```

### 4.4 Explicitly Specify Upstream DNS Servers (Optional)

To explicitly configure the router as the upstream DNS server, use the following configuration:

```ini
[Resolve]
DNS=192.168.1.1
DNSStubListener=yes
DNSStubListenerExtra=192.168.1.10
ReadEtcHosts=yes
```

However, specifying `DNS=` does not necessarily disable DNS servers obtained through per-interface network configuration.

If upstream DNS servers must be strictly controlled, adjust the automatic DNS acquisition settings in NetworkManager or systemd-networkd accordingly.

## 5. Override DNS Resolution for Selected FQDNs

### 5.1 Edit /etc/hosts

Edit `/etc/hosts` on the Linux DNS server.

```bash
sudoedit /etc/hosts
```

Append the following entries while preserving the existing contents:

```text
# Split-Horizon DNS
192.168.1.20 app.example.com
192.168.1.21 nas.example.com
192.168.1.22 git.example.com
```

For address queries targeting these FQDNs, systemd-resolved prioritizes the IP addresses defined in `/etc/hosts`.

FQDNs that are not locally defined continue to be resolved through the normal upstream DNS resolution process.

### 5.2 DNS Resolution Behavior

| Query | Response source | Response |
|---|---|---|
| `app.example.com` | `/etc/hosts` | `192.168.1.20` |
| `nas.example.com` | `/etc/hosts` | `192.168.1.21` |
| `git.example.com` | `/etc/hosts` | `192.168.1.22` |
| `www.example.com` | Cache / Upstream DNS | Standard DNS records |
| `google.com` | Cache / Upstream DNS | Standard DNS records |

### 5.3 DNS Query Processing Flow

```mermaid
flowchart TD
    Start["Receive DNS Query"]
    Local{"Can the query be answered<br/>using local definitions?"}
    Cache{"Does a valid cached<br/>response exist?"}
    Hosts["Respond Using Local Definitions"]
    Cached["Respond From Cache"]
    Upstream["Query Upstream DNS"]
    Store["Cache Response When Applicable"]
    Response["Return Response to Client"]

    Start --> Local
    Local -->|Yes| Hosts
    Local -->|No| Cache
    Cache -->|Yes| Cached
    Cache -->|No| Upstream
    Upstream --> Store
    Store --> Response
    Hosts --> Response
    Cached --> Response
```

This diagram represents the conceptual processing flow for this use case rather than the complete internal implementation of systemd-resolved.

## 6. Apply the Configuration

Restart systemd-resolved:

```bash
sudo systemctl restart systemd-resolved
sudo resolvectl flush-caches
```

Inspect the effective configuration:

```bash
systemd-analyze cat-config systemd/resolved.conf
```

Check listening sockets:

```bash
sudo ss -lntup 'sport = :53'
```

Expected output (excerpt):

```text
udp  UNCONN  127.0.0.53:53
udp  UNCONN  192.168.1.10:53
tcp  LISTEN  127.0.0.53:53
tcp  LISTEN  192.168.1.10:53
```

Depending on the systemd version, additional local stub listeners may also appear.

Verify that `192.168.1.10:53` is listening on both TCP and UDP.

Check for configuration errors:

```bash
journalctl -u systemd-resolved -b --no-pager
```

## 7. Configure the Firewall

Restrict access to the DNS service to trusted LAN subnets.

### Using UFW

```bash
sudo ufw allow from 192.168.1.0/24 \
    to 192.168.1.10 port 53 proto udp

sudo ufw allow from 192.168.1.0/24 \
    to 192.168.1.10 port 53 proto tcp
```

Verify the firewall configuration:

```bash
sudo ufw status verbose
```

Review existing firewall rules and default policies to ensure that DNS queries originating outside the trusted LAN are not permitted.

```mermaid
flowchart LR
    LAN["Trusted LAN"]
    WAN["Internet"]
    FW["Firewall"]
    DNS["systemd-resolved<br/>TCP/UDP 53"]

    LAN -->|Allow| FW
    FW --> DNS
    WAN -->|Deny| Block["DROP / REJECT"]
```

Exposing the DNS service to the public Internet may result in its abuse as an open resolver, including participation in DNS amplification attacks.

Do not configure port forwarding for port 53 on the router.

## 8. Verify DNS Server Operation

Use the `dig` command from another client on the LAN.

### 8.1 Verify Overridden A Records

```bash
dig @192.168.1.10 app.example.com A +short
```

Expected result:

```text
192.168.1.20
```

### 8.2 Verify Non-overridden Records

```bash
dig @192.168.1.10 google.com A +short
```

Verify that a normal DNS resolution result is returned.

### 8.3 Compare Against Upstream DNS

```bash
dig @192.168.1.1 app.example.com A +short

dig @192.168.1.10 app.example.com A +short
```

Expected results, respectively:

```text
203.0.113.10
192.168.1.20
```

### 8.4 Verify DNS Queries Over TCP

```bash
dig @192.168.1.10 app.example.com A +tcp
```

Verify that DNS queries over TCP also receive valid responses.

### 8.5 Verify IPv6 and HTTPS/SVCB Records

```bash
dig @192.168.1.10 app.example.com AAAA

dig @192.168.1.10 app.example.com HTTPS

dig @192.168.1.10 app.example.com SVCB
```

When only an IPv4 address is defined in `/etc/hosts`, AAAA queries typically return a NODATA response.

However, queries for non-address records such as HTTPS and SVCB may still be forwarded to upstream DNS servers.

If public DNS contains IPv6 addresses or HTTPS/SVCB records, verify the actual destination selected by client applications.

## 9. Distribute the DNS Server Through DHCP

Modify the router or DHCP server configuration to distribute the Linux DNS server to LAN clients.

| DHCP parameter | Value |
|---|---|
| Default gateway | `192.168.1.1` |
| Primary DNS server | `192.168.1.10` |
| Secondary DNS server | Not configured |
| Subnet mask | `255.255.255.0` |

For IPv4, this involves modifying DHCP Option 6 (Domain Name Server).

```mermaid
sequenceDiagram
    participant C as LAN Client
    participant R as DHCP Server
    participant D as systemd-resolved
    participant U as Upstream DNS

    C->>R: DHCP Discover
    R-->>C: DHCP Offer
    C->>R: DHCP Request
    R-->>C: DHCP ACK / DNS: 192.168.1.10

    C->>D: app.example.com A
    D-->>C: 192.168.1.20

    C->>D: google.com A
    D->>U: google.com A
    U-->>D: DNS Response
    D-->>C: DNS Response
```

### 9.1 Secondary DNS Server Considerations

Do not configure secondary DNS servers that do not implement the same Split-Horizon DNS configuration, such as:

- The router's own DNS resolver
- Google Public DNS (`8.8.8.8`)
- Cloudflare DNS (`1.1.1.1`)

Clients do not necessarily prioritize the primary DNS server and may bypass Split-Horizon DNS by querying another configured resolver.

For redundancy, deploy an additional DNS server with identical local hostname mappings.

### 9.2 IPv6 Considerations

In IPv6-enabled environments, also check DNS servers distributed through:

- Router Advertisement / RDNSS
- DHCPv6

Changing only the IPv4 DHCP configuration may allow clients to continue using alternative DNS servers advertised over IPv6.

If necessary, distribute the Split-Horizon DNS server through the IPv6 configuration as well.

### 9.3 Avoid DNS Resolution Loops

If the Linux DNS server obtains its DNS configuration through DHCP, ensure that it does not configure itself as its own upstream DNS server.

Correct configuration:

```mermaid
flowchart LR
    Client["Client"]
    Linux["Linux DNS<br/>192.168.1.10"]
    Router["Router<br/>192.168.1.1"]
    External["External DNS"]

    Client --> Linux
    Linux --> Router
    Router --> External
```

Incorrect configuration:

```mermaid
flowchart LR
    Client["Client"]
    Linux["Linux DNS<br/>192.168.1.10"]
    Router["Router<br/>192.168.1.1"]

    Client --> Linux
    Linux -->|"Upstream DNS"| Router
    Router -->|"Upstream DNS"| Linux

    style Linux stroke:#dc2626,stroke-width:2px
    style Router stroke:#dc2626,stroke-width:2px
```

Distinguish between the DNS servers distributed by the router through DHCP and the upstream DNS servers used by the router itself.

For the Linux DNS server, another option is to disable automatic DNS acquisition through DHCP and configure appropriate upstream DNS servers independently.

## 10. Configure Local DNS Resolution on the Linux Host (Optional)

To make the Linux host itself use systemd-resolved for DNS resolution, inspect the current state of `/etc/resolv.conf`.

```bash
ls -l /etc/resolv.conf
```

After reviewing the existing network management configuration, create the following symbolic link if necessary:

```bash
sudo ln -sf \
    /run/systemd/resolve/stub-resolv.conf \
    /etc/resolv.conf
```

Verify the configuration:

```bash
cat /etc/resolv.conf
```

Expected entry:

```text
nameserver 127.0.0.53
```

```mermaid
flowchart TD
    App["Linux Application"]
    Conf["/etc/resolv.conf"]
    Stub["DNS Stub Listener<br/>127.0.0.53:53"]
    Resolved["systemd-resolved"]
    Hosts["/etc/hosts"]
    Upstream["Upstream DNS"]

    App --> Conf
    Conf --> Stub
    Stub --> Resolved
    Resolved --> Hosts
    Resolved --> Upstream
```

This change is not mandatory if the Linux host only needs to provide DNS services to other LAN clients.

## 11. Capabilities and Limitations

| Feature | Support |
|---|---|
| IPv4 overrides for selected FQDNs | Supported |
| IPv6 overrides for selected FQDNs | Supported |
| Automatic upstream DNS acquisition | Supported |
| Explicit upstream DNS configuration | Supported |
| DNS caching | Supported |
| PTR responses based on hosts entries | Supported |
| DNS queries over TCP and UDP | Supported |
| Wildcard hostname overrides | Not supported |
| Arbitrary MX/TXT records through hosts | Not supported |
| Client IP-based response policies | Not supported |
| Authoritative DNS server operation | Not supported |

### 11.1 Wildcard Limitations

`/etc/hosts` does not support wildcard hostname mappings.

The following configuration is not supported:

```text
192.168.1.20 *.example.com
```

Each target FQDN must be explicitly defined:

```text
192.168.1.20 app.example.com
192.168.1.20 api.example.com
192.168.1.20 www.example.com
```

### 11.2 Static DNS Record Support

systemd v261 and later also support static DNS record definitions through `ReadStaticRecords=` and `/etc/systemd/resolve/static.d/*.rr`.

Consult the documentation corresponding to the installed systemd version for supported features and record types.

This guide uses `/etc/hosts` for compatibility with a broader range of systemd versions.

### 11.3 Effects on Existing Hosts Entries

When `ReadEtcHosts=yes` is enabled, all existing entries in `/etc/hosts` can affect DNS resolution, not just those added specifically for Split-Horizon DNS.

Because `/etc/hosts` is not a dedicated DNS override configuration file, check for conflicting or unintended existing entries.

### 11.4 DNS Transparency

systemd-resolved is not a simple transparent DNS packet proxy. It is a DNS resolver that incorporates caching and local name resolution mechanisms.

Consequently, it does not guarantee that upstream DNS responses will always be returned unchanged at the byte level.

## 12. Considerations When Replacing Hairpin NAT

### 12.1 DNS over HTTPS (DoH)

Browsers or operating systems using independent DoH, DoT, or VPN-provided DNS services may bypass the LAN DNS server.

```mermaid
flowchart TD
    Browser["Browser"]
    Decision{"Independent DoH enabled?"}
    Local["LAN DNS Server"]
    Public["External DoH Server"]
    PrivateIP["192.168.1.20"]
    GlobalIP["203.0.113.10"]
    Success["Direct Connection to Internal Server"]
    Failure["Hairpin NAT May Be Required"]

    Browser --> Decision
    Decision -->|No| Local
    Decision -->|Yes| Public
    Local --> PrivateIP
    Public --> GlobalIP
    PrivateIP --> Success
    GlobalIP --> Failure
```

Adjust client-side Secure DNS settings as necessary.

### 12.2 DNS Caching

Immediately after configuration changes, clients may retain previously cached DNS records.

Linux:

```bash
sudo resolvectl flush-caches
```

Windows:

```powershell
ipconfig /flushdns
```

macOS:

```bash
sudo dscacheutil -flushcache
sudo killall -HUP mDNSResponder
```

Clear browser-specific DNS caches when necessary.

### 12.3 NAT Port Translation

Split-Horizon DNS modifies IP address resolution but does not perform port translation.

For example, consider the following NAT configuration:

```text
203.0.113.10:443
    ↓ DNAT
192.168.1.20:8443
```

A direct connection using Split-Horizon DNS instead follows this path:

```text
app.example.com:443
    ↓ DNS
192.168.1.20:443
```

The connection fails if the internal server is not listening on port 443.

In this case, the internal server's listening port must be changed, or an internal reverse proxy or equivalent port translation mechanism must be introduced.

### 12.4 HTTPS Certificates

Because the FQDN used by the client remains unchanged, existing TLS certificates can generally be reused.

```mermaid
flowchart TD
    URL["https://app.example.com"]
    DNS["Split-Horizon DNS"]
    IP["192.168.1.20"]
    TLS["TLS Connection<br/>SNI: app.example.com"]
    Cert["Certificate<br/>SAN: app.example.com"]
    Result["Successful Certificate Validation"]

    URL --> DNS
    DNS --> IP
    IP --> TLS
    TLS --> Cert
    Cert --> Result
```

The internal server or internal reverse proxy must present a valid, trusted certificate corresponding to the requested FQDN.

## 13. Troubleshooting

| Symptom | Potential causes and checks |
|---|---|
| DNS queries time out | Firewall, listening IP address, network connectivity |
| Port 53 is not listening | Port conflicts, systemd version, configuration errors |
| Public IP address is returned | Hosts entries, ReadEtcHosts setting, queried DNS server |
| Standard domains cannot be resolved | Upstream DNS configuration, DNS resolution loops |
| Only some clients work correctly | DoH, VPN, IPv6 DNS, secondary DNS servers |
| DNS works but connections fail | Port translation, internal server firewall, routing |
| HTTPS certificate errors occur | Internal server certificate, SNI, virtual host configuration |
| Configuration changes are not reflected | Client-side or browser DNS caches |

Diagnostic commands:

```bash
# Service status
systemctl status systemd-resolved

# Effective configuration
systemd-analyze cat-config systemd/resolved.conf

# Upstream DNS configuration
resolvectl status
resolvectl dns

# Listening sockets
sudo ss -lntup 'sport = :53'

# DNS queries
dig @192.168.1.10 app.example.com A
dig @192.168.1.10 google.com A

# Capture DNS traffic
sudo tcpdump -ni any 'port 53'

# Service logs
journalctl -u systemd-resolved -b --no-pager
```

## 14. Minimal Configuration

Assuming the existing systemd-resolved service and upstream DNS configuration are functioning correctly, the core configuration requires only the following two files.

### /etc/systemd/resolved.conf.d/10-split-dns.conf

```ini
[Resolve]
DNSStubListenerExtra=192.168.1.10
ReadEtcHosts=yes
```

### /etc/hosts (Append)

```text
# Split-Horizon DNS
192.168.1.20 app.example.com
192.168.1.21 nas.example.com
192.168.1.22 git.example.com
```

### Apply the Configuration

```bash
sudo systemctl restart systemd-resolved
```

### Verify Operation

```bash
dig @192.168.1.10 app.example.com A +short
dig @192.168.1.10 google.com A +short
```

### Configure Clients

Through DHCP or static configuration, change the DNS server used by LAN clients to:

```text
192.168.1.10
```

Adjust firewall rules, IPv6 DNS distribution, and the DNS server's own upstream DNS configuration as necessary.

## 15. References

- Official systemd documentation: [resolved.conf(5)](https://www.freedesktop.org/software/systemd/man/latest/resolved.conf.html)
- Official systemd documentation: [systemd-resolved.service(8)](https://www.freedesktop.org/software/systemd/man/latest/systemd-resolved.service.html)
- Official systemd documentation: [resolvectl(1)](https://www.freedesktop.org/software/systemd/man/latest/resolvectl.html)
- systemd implementation source: [systemd/systemd — src/resolve](https://github.com/systemd/systemd/tree/main/src/resolve)

Documentation corresponding to the installed systemd version can be accessed using:

```bash
man resolved.conf
man systemd-resolved
man resolvectl
```

## 16. Conclusion

By combining `DNSStubListenerExtra=` and `ReadEtcHosts=`, systemd-resolved can override DNS resolution for selected FQDNs without requiring additional DNS daemons.

```mermaid
flowchart LR
    Client["LAN Client"]
    DNS["systemd-resolved"]
    Hosts["/etc/hosts"]
    Upstream["Existing Upstream DNS"]

    Client --> DNS
    DNS -->|"Selected FQDNs"| Hosts
    DNS -->|"Other Queries"| Upstream
```

This architecture provides the following advantages:

- No additional DNS daemons required.
- Existing upstream DNS configuration is preserved.
- Minimal configuration and maintenance overhead.
- No modifications to public DNS records.
- Internal access without relying on Hairpin NAT.
- Built-in DNS caching through systemd-resolved.

This is a lightweight, low-dependency Split-Horizon DNS architecture suitable for overriding address resolution for a limited number of FQDNs.

**Validation note:** This guide assumes the example network architecture described above. The configuration has not been tested on a live system. Before deployment, verify the installed systemd version, existing network configuration, upstream DNS settings, and firewall policies.
