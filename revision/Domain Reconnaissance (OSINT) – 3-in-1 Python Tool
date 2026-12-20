Domain Reconnaissance (OSINT) – 3-in-1 Python Tool
Use responsibly: Perform reconnaissance only on domains and DNS infrastructure you own or have explicit permission to assess. DNS zone-transfer checks and active subdomain enumeration can generate traffic and may be restricted by the target.

I. OSINT on a Target Domain
Replace d_n with the target domain name.
1. WHOIS information
1. whois d_n
2. nmap -sn --script whois-* d_n
3. whois.com
2. DNS record discovery
1. dnsrecon -d domain_name
2. dnsrecon -r ip
3. dig domain_name
4. dig -x ip
5. nslookup d_n
6. DNSDumpster
3. Domain and subdomain discovery
1. DNSDumpster
2. crt.sh – Certificate Transparency Search
3. python3 Subbrute.py d_n
4. python3 Sublist3r.py -d d_n
5. nmap --script dns-brute d_n
II. Combined Python Reconnaissance Script
The following script combines three modules into one execution:
1. WHOIS lookup
2. DNS record enumeration and an AXFR attempt against discovered name servers
3. Passive and lightweight active subdomain discovery, followed by IPv4 resolution
It prompts for a domain, runs the modules in order, and saves the output to <domain>_recon.txt.
1. Install dependencies
pip install python-whois dnspython requests
On externally managed Python installations, avoid forcing a system-wide pip installation with --break-system-packages unless you understand the risks. Prefer a virtual environment:
python3 -m venv .venv
source .venv/bin/activate
python -m pip install python-whois dnspython requests
2. Create the Python file
nano recon_tool.py
3. Script: recon_tool.py
# Install dependencies before running:
# pip install python-whois dnspython requests

import whois
import dns.resolver
import dns.query
import dns.zone
import dns.exception
import requests
import socket
import re
from datetime import datetime

# ==========================================
# CONFIGURATION
# ==========================================

RESET = "\\033[0m"
GREEN = "\\033[92m"
CYAN = "\\033[96m"
YELLOW = "\\033[93m"
RED = "\\033[91m"
BOLD = "\\033[1m"

report = []

COMMON_SUBDOMAINS = [
    "www", "mail", "ftp", "admin", "dev",
    "test", "staging", "api", "portal", "vpn",
    "intranet", "webmail", "blog", "shop", "app",
    "db", "ns1", "ns2", "internal", "support",
    "remote", "login", "dashboard", "cloud", "cdn",
    "git", "jenkins", "m", "server", "secure"
]


# ==========================================
# OUTPUT HANDLER
# ==========================================

def output(message="", color=""):
    print(color + str(message) + RESET)

    # Remove ANSI color codes before saving
    clean_message = re.sub(r"\\033\\[[0-9;]*m", "", str(message))
    report.append(clean_message)


def section(title):
    output("\\n" + "=" * 60, CYAN)
    output(title, BOLD + CYAN)
    output("=" * 60, CYAN)


# ==========================================
# 1. WHOIS LOOKUP
# ==========================================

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
        output(f"WHOIS lookup skipped/failed: {error}", YELLOW)


# ==========================================
# 2. DNS RECORD ENUMERATION
# ==========================================

def dns_enumeration(domain):
    section("=== 2. DNS RECORDS ===")

    record_types = ["A", "AAAA", "MX", "NS", "TXT", "CNAME", "SOA"]
    discovered_ns = []

    resolver = dns.resolver.Resolver()
    resolver.timeout = 3
    resolver.lifetime = 5

    for record_type in record_types:
        output(f"\\n[{record_type} Records]", CYAN)

        try:
            answers = resolver.resolve(domain, record_type)

            for answer in answers:
                output(str(answer), GREEN)

                if record_type == "NS":
                    ns = str(answer).rstrip(".")
                    discovered_ns.append(ns)

        except dns.resolver.NoAnswer:
            output("No records found.", YELLOW)
        except dns.resolver.NXDOMAIN:
            output("Domain does not exist.", RED)
        except dns.exception.Timeout:
            output("DNS query timed out.", RED)
        except Exception as error:
            output(f"Query failed: {error}", YELLOW)

    # DNS Zone Transfer (AXFR)
    output("\\n[DNS Zone Transfer - AXFR]", CYAN)

    if not discovered_ns:
        output("No name servers discovered.", YELLOW)

    for ns in set(discovered_ns):
        try:
            ns_ip = socket.gethostbyname(ns)
            output(f"Testing AXFR against {ns} ({ns_ip})")

            zone = dns.zone.from_xfr(
                dns.query.xfr(
                    ns_ip,
                    domain,
                    timeout=5,
                    lifetime=10
                )
            )

            if zone:
                output(f"[SUCCESS] Zone transfer allowed: {ns}", RED)

                for name, node in zone.nodes.items():
                    output(f"{name}.{domain}", GREEN)
            else:
                output(f"No zone data returned by {ns}", YELLOW)

        except Exception as error:
            output(f"AXFR unsuccessful for {ns}: {error}", YELLOW)


# ==========================================
# 3. DOMAIN & SUBDOMAIN DISCOVERY
# ==========================================

def subdomain_discovery(domain):
    section("=== 3. DOMAINS & SUBDOMAINS ===")

    discovered = set()

    # Passive Discovery - crt.sh
    output("\\n[Passive Discovery - crt.sh]", CYAN)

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
        output(f"crt.sh lookup skipped/failed: {error}", YELLOW)

    # Active Discovery - Common Subdomains
    output("\\n[Active Discovery - Common Subdomains]", CYAN)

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
            # A missing or unresolvable name is not a fatal error.
            pass

    output(f"Active subdomains found: {len(active_found)}", GREEN)

    discovered.update(active_found)
    discovered.add(domain)

    # Resolve IPv4 addresses for all unique discovered names
    output("\\n[IPv4 Resolution]", CYAN)

    for hostname in sorted(discovered):
        try:
            answers = resolver.resolve(hostname, "A")
            ips = [str(answer) for answer in answers]

            output(f"{hostname} --> {', '.join(ips)}", GREEN)

        except Exception:
            output(f"{hostname} --> No IPv4 address found", YELLOW)

    output(
        f"\\nTotal unique domains/subdomains: {len(discovered)}",
        CYAN
    )


# ==========================================
# MAIN FUNCTION
# ==========================================

def main():
    output("\\n" + "=" * 60, GREEN)
    output("       DOMAIN RECONNAISSANCE TOOL", BOLD + GREEN)
    output("=" * 60, GREEN)

    domain = input(
        "Enter target domain (e.g., example.com): "
    ).strip().lower().rstrip(".")

    # Strip http:// or https:// if pasted by mistake
    domain = re.sub(r"^https?://", "", domain).split("/")[0]

    # Basic input validation. This accepts ordinary public domains
    # and lab names such as target.local.
    if not domain or "." not in domain or " " in domain:
        output(
            "Invalid domain format. Enter a domain such as example.com "
            "or target.local.",
            RED
        )
        return

    output(f"\\nTarget Domain: {domain}", GREEN)
    output(f"Scan Started: {datetime.now()}", CYAN)

    # Run all three modules in the required order
    whois_lookup(domain)
    dns_enumeration(domain)
    subdomain_discovery(domain)

    # Save report in the current working directory
    filename = f"{domain}_recon.txt"

    try:
        with open(filename, "w", encoding="utf-8") as file:
            file.write("\\n".join(report))
            file.write(f"\\n\\nScan Completed: {datetime.now()}\\n")

        output(f"\\nReport saved successfully: {filename}", GREEN)

    except Exception as error:
        output(f"Report saving failed: {error}", RED)

    output("\\nReconnaissance completed.", BOLD + GREEN)


if __name__ == "__main__":
    main()
4. Save and execute
In nano:
1. Press Ctrl + O to write the file.
2. Press Enter to confirm the filename.
3. Press Ctrl + X to exit.
Run the script:
python3 recon_tool.py
Enter the target when prompted:
Enter target domain (e.g., example.com): example.com
5. Expected execution order
============================================================
       DOMAIN RECONNAISSANCE TOOL
============================================================

=== 1. WHOIS ===
Registrar:
Organization:
Creation Date:
Expiration Date:
Updated Date:
Name Servers:

=== 2. DNS RECORDS ===
[A Records]
[AAAA Records]
[MX Records]
[NS Records]
[TXT Records]
[CNAME Records]
[SOA Records]
[DNS Zone Transfer - AXFR]

=== 3. DOMAINS & SUBDOMAINS ===
[Passive Discovery - crt.sh]
[Active Discovery - Common Subdomains]
[IPv4 Resolution]

Report saved successfully: example.com_recon.txt
Reconnaissance completed.
Output varies according to DNS configuration, WHOIS privacy, network connectivity, and the records exposed by the target. The example above illustrates the layout, not guaranteed results.

III. Important Notes
- whois data may be incomplete or privacy-protected.
- crt.sh requires internet access and may return no matching certificates.
- The built-in brute-force module checks 30 common subdomain names using DNS A-record queries.
- AXFR is attempted against discovered name servers. Most public DNS servers reject unauthorized zone transfers.
- The script does not implement the full functionality of SubBrute, Sublist3r, DNSRecon, or Nmap.
- A DNS resolution failure does not necessarily mean a hostname does not exist; it may be caused by network restrictions or DNS configuration.
IV. Quick Revision
Module	Main tools / methods	Purpose
WHOIS	whois, python-whois	Domain registration information
DNS enumeration	dig, nslookup, dnsrecon, dnspython	Discover DNS records
Zone transfer	AXFR	Test whether a DNS server permits zone transfer
Passive discovery	crt.sh	Find names in certificate transparency logs
Active discovery	Subdomain wordlist and DNS queries	Check common subdomain names
IP resolution	A-record lookup	Map discovered hostnames to IPv4 addresses
