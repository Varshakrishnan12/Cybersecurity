# 🔍 OSINT – Domain Reconnaissance Cheatsheet

## 1. WHOIS Information

```bash
whois domain_name
nmap -sn --script whois-* domain_name
```

Website: https://www.whois.com/

## 2. DNS Record Enumeration

```bash
dnsrecon -d domain_name
dnsrecon -r IP_range
dig domain_name
dig -x IP_address
nslookup domain_name
```

Website: https://dnsdumpster.com/

## 3. Domain & Subdomain Discovery

```bash
python3 Subbrute.py domain_name
python3 Sublist3r.py -d domain_name
nmap --script dns-brute domain_name
```

Websites:
- https://dnsdumpster.com/
- https://crt.sh/

---

## 4. Python Automation – WHOIS + DNS + Subdomain Discovery

### Install Dependencies

```bash
pip install python-whois dnspython requests
```

### Create File

```bash
nano recon_tool.py
```

### Python Code

```python
import whois
import dns.resolver
import dns.query
import dns.zone
import requests
import socket
import re
from datetime import datetime

RESET = "\033[0m"
GREEN = "\033[92m"
CYAN = "\033[96m"
YELLOW = "\033[93m"
RED = "\033[91m"
BOLD = "\033[1m"

report = []

COMMON_SUBDOMAINS = [
    "www", "mail", "ftp", "admin", "dev",
    "test", "staging", "api", "portal", "vpn",
    "intranet", "webmail", "blog", "shop", "app",
    "db", "ns1", "ns2", "internal", "support",
    "remote", "login", "dashboard", "cloud", "cdn",
    "git", "jenkins", "m", "server", "secure"
]


# OUTPUT HANDLER

def output(message="", color=""):
    print(color + str(message) + RESET)
    clean_message = re.sub(r'\033\[[0-9;]*m', '', str(message))
    report.append(clean_message)


def section(title):
    output("\n" + "=" * 60, CYAN)
    output(title, BOLD + CYAN)
    output("=" * 60, CYAN)


# 1. WHOIS LOOKUP

def whois_lookup(domain):
    section("=== 1. WHOIS ===")

    try:
        data = whois.whois(domain)

        fields = {
            "Registrar": data.registrar,
            "Organization": data.org,
            "Creation Date": data.creation_date,
            "Expiration Date": data.expiration_date,
            "Updated Date": data.updated_date,
            "Name Servers": data.name_servers
        }

        for key, value in fields.items():
            if value:
                output(f"{key}: {value}", GREEN)
            else:
                output(f"{key}: Not available", YELLOW)

    except Exception as error:
        output(f"WHOIS lookup failed: {error}", YELLOW)


# 2. DNS ENUMERATION

def dns_enumeration(domain):
    section("=== 2. DNS RECORDS ===")

    record_types = ["A", "AAAA", "MX", "NS",
                    "TXT", "CNAME", "SOA"]

    discovered_ns = []

    resolver = dns.resolver.Resolver()
    resolver.timeout = 3
    resolver.lifetime = 5

    for record_type in record_types:
        output(f"\n[{record_type} Records]", CYAN)

        try:
            answers = resolver.resolve(domain, record_type)

            for answer in answers:
                output(str(answer), GREEN)

                if record_type == "NS":
                    discovered_ns.append(str(answer).rstrip("."))

        except Exception as error:
            output(f"Query failed: {error}", YELLOW)

    # DNS Zone Transfer (AXFR)

    output("\n[DNS Zone Transfer - AXFR]", CYAN)

    for ns in set(discovered_ns):
        try:
            ns_ip = socket.gethostbyname(ns)

            zone = dns.zone.from_xfr(
                dns.query.xfr(
                    ns_ip, domain,
                    timeout=5, lifetime=10
                )
            )

            if zone:
                output(f"[SUCCESS] Zone transfer allowed: {ns}", RED)

                for name in zone.nodes:
                    output(f"{name}.{domain}", GREEN)

        except Exception as error:
            output(f"AXFR unsuccessful: {error}", YELLOW)


# 3. DOMAIN & SUBDOMAIN DISCOVERY

def subdomain_discovery(domain):
    section("=== 3. DOMAINS & SUBDOMAINS ===")

    discovered = set()

    # Passive Discovery - crt.sh

    output("\n[Passive Discovery - crt.sh]", CYAN)

    try:
        url = "https://crt.sh"

        response = requests.get(
            url,
            params={"q": f"%.{domain}", "output": "json"},
            timeout=15,
            headers={"User-Agent": "ReconTool/1.0"}
        )

        response.raise_for_status()
        results = response.json()

        for entry in results:
            names = entry.get("name_value", "")

            for name in names.splitlines():
                name = name.strip().lower().rstrip(".")

                if name.startswith("*."):
                    name = name[2:]

                if name == domain or name.endswith("." + domain):
                    discovered.add(name)

        output(f"Passive subdomains found: {len(discovered)}", GREEN)

    except Exception as error:
        output(f"crt.sh lookup failed: {error}", YELLOW)

    # Active Discovery - Common Subdomains

    output("\n[Active Discovery - Common Subdomains]", CYAN)

    resolver = dns.resolver.Resolver()
    resolver.timeout = 2
    resolver.lifetime = 3

    active_found = set()

    for prefix in COMMON_SUBDOMAINS:
        subdomain = f"{prefix}.{domain}"

        try:
            answers = resolver.resolve(subdomain, "A")

            if answers:
                active_found.add(subdomain)
                output(f"[FOUND] {subdomain}", GREEN)

        except Exception:
            pass

    output(f"Active subdomains found: {len(active_found)}", GREEN)

    discovered.update(active_found)
    discovered.add(domain)

    # IPv4 Resolution

    output("\n[IPv4 Resolution]", CYAN)

    for hostname in sorted(discovered):
        try:
            answers = resolver.resolve(hostname, "A")
            ips = [str(answer) for answer in answers]

            output(f"{hostname} --> {', '.join(ips)}", GREEN)

        except Exception:
            output(f"{hostname} --> No IPv4 address found", YELLOW)

    output(f"\nTotal unique domains/subdomains: {len(discovered)}", CYAN)


# MAIN FUNCTION

def main():
    output("\n" + "=" * 60, GREEN)
    output("       DOMAIN RECONNAISSANCE TOOL", BOLD + GREEN)
    output("=" * 60, GREEN)

    domain = input(
        "Enter target domain (e.g., example.com): "
    ).strip().lower().rstrip(".")

    domain = re.sub(
        r'^https?://', '', domain
    ).split('/')[0]

    if not domain or "." not in domain or " " in domain:
        output("Invalid domain format.", RED)
        return

    output(f"\nTarget Domain: {domain}", GREEN)
    output(f"Scan Started: {datetime.now()}", CYAN)

    whois_lookup(domain)
    dns_enumeration(domain)
    subdomain_discovery(domain)

    # Save Report

    filename = f"{domain}_recon.txt"

    try:
        with open(filename, "w", encoding="utf-8") as file:
            file.write("\n".join(report))
            file.write(f"\n\nScan Completed: {datetime.now()}")

        output(f"\nReport saved: {filename}", GREEN)

    except Exception as error:
        output(f"Report saving failed: {error}", RED)

    output("\nReconnaissance completed.", BOLD + GREEN)


if __name__ == "__main__":
    main()
```

### Save & Execute

```bash
Ctrl + O
Enter
Ctrl + X

python3 recon_tool.py
```

### Output

```text
example.com_recon.txt
```

**Note:** Use only on authorized domains.
