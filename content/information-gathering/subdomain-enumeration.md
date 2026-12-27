---
menu: "Subdomain Enumeration"
title: "Subdomain Enumeration: The Ultimate Guide"
description: "How to enumerate subdomains with subfinder, Amass, BBOT, crt.sh, gobuster and massdns: passive and active techniques, with commands for each."
---

# Subdomain Enumeration

## At a Glance

Sub-domain enumeration is
the process of finding sub-domains
for one or more domains.
It helps to broaden the attack surface,
find hidden applications,
and forgotten subdomains.

{{<note>}}
Vulnerabilities tend to be present
across multiple domains and applications
of the same organization.
{{</note>}}

#### Passive Enumeration

- [Certificate Transparency](#certificate-transparency)
- [Google Dorking](#google-dorking)
- [DNS Aggregators](#dns-aggregators)
- [ASN Enumeration](#asn-enumeration)
- [Subject Alternate Name (SAN)](#subject-alternate-name-san)
- [Rapid7 Forward DNS dataset](#rapid7-forward-dns-dataset)

#### Active Enumeration

- [Brute Force Enumeration](#brute-force-enumeration)
- [Zone Transfer](#zone-transfer)
- [DNS Records](#dns)
- [Content Security Policy (CSP) Header](#content-security-policy-csp)

## Tools

#### BBOT [^bbot]
```sh
# subdomains
bbot -t {{< param "war.rdomain" >}} -p subdomain-enum

# subdomains (passive only)
bbot -t {{< param "war.rdomain" >}} -p subdomain-enum -rf passive

# subdomains + port scan + web screenshots
bbot -t {{< param "war.rdomain" >}} -p subdomain-enum -m portscan gowitness -n my_scan -o .
```
{{<details "Parameters">}}
- `-t`: Target domain(s).
- `-p`: Enable a preset.
- `-rf passive`: Only enable passive modules.
- `-m`: Enable individual modules.
- `-n`: Name your scan (default: random name).
- `-o`: Choose your output directory.
- API keys go in `~/.config/bbot/secrets.yml`.
{{</details>}}

#### subfinder [^subfinder]
```sh
subfinder -d {{< param "war.rdomain" >}} -all -o results.txt
```
{{<details "Parameters">}}
- `-d`: Domains to find subdomains for.
- `-all`: Use all sources (slower).
- `-o`: File to write output to.
- `-nW`: Only show subdomains that resolve.
- API keys go in `~/.config/subfinder/provider-config.yaml`.
{{</details>}}

#### Amass [^amass]
```sh
# collect
amass enum -d {{< param "war.rdomain" >}}

# print the results
amass subs -names -d {{< param "war.rdomain" >}} -o results.txt
```
{{<details "Parameters">}}
- `-d`: Domain names separated by commas.
- `-names`: Print only the discovered names.
- `-o`: Path to the text file containing terminal `stdout`/`stderr`.
{{</details>}}

{{<note>}}
Since version 5, `amass enum` is passive by default
and stores what it finds in a database.
Use `amass subs` to read it.
{{</note>}}

## Certificate Transparency

Certificate Transparency (CT) is an Internet security standard
and open-source framework
for monitoring and auditing digital certificates.
It creates a system of public logs
to record all certificates issued by publicly trusted CAs,
allowing efficient identification of mistakenly
or maliciously issued certificates.[^certificate-transparency]

Some CT Logs search engines:

- https://crt.sh/
- https://platform.censys.io/
- [More CT monitors](https://certificate.transparency.dev/monitors/)

#### `crt.sh` JSON Interface

```sh
curl -s 'https://crt.sh/?q={{< param "war.rdomain" >}}&output=json' | jq -r '.[].name_value' | sed 's/^\*\.//' | sort -u
```

{{<note>}}
crt.sh is often overloaded.
If the output is empty, try again
or use the [PostgreSQL interface](#crtsh-postgresql-interface).
{{</note>}}

#### massdns [^massdns]
```sh
./scripts/ct.py {{< param "war.rdomain" >}} | ./bin/massdns -r ./lists/resolvers.txt -o S -w results.txt
```
{{<details "Parameters">}}
- `-r`: Text file containing DNS resolvers.
- `-o`: Flags for output formatting.
- `-w`: Write to the specified output file.
{{</details>}}

#### `crt.sh` PostgreSQL Interface

```sh
#!/bin/sh

query="SELECT DISTINCT NAME_VALUE FROM certificate_and_identities cai WHERE plainto_tsquery('certwatch', '$1') @@ identities(cai.CERTIFICATE) AND cai.NAME_VALUE ILIKE '%.$1';"

echo "$query" | psql -t -A -h crt.sh -p 5432 -U guest certwatch | sed 's/^\*\.//' | sort -u
```

## Google Dorking

Use the `site:` operator to filter
results for the given domain.
Generally,
"`*`" matches any token,
meaning,
an entire term without spaces.

```text
site:*.{{< param "war.rdomain" >}}
```

{{<note>}}
Other search engines,
like [Bing](https://www.bing.com) and [DuckDuckGo](http://www.duckduckgo.com),
offer similar advanced search operators:
- [Bing Advanced Search Keywords](https://help.bing.microsoft.com/#apex/bing/en-us/10001/-1)
- [DuckDuckGo Search Syntax](https://help.duckduckgo.com/duckduckgo-help-pages/results/syntax/)
- [Google Advanced Search Operators](https://docs.google.com/document/d/1ydVaJJeL1EYbWtlfj9TPfBTE5IBADkQfZrQaBZxqXGs/edit)
{{</note>}}

## DNS Aggregators

- [VirusTotal Passive DNS replication](https://www.virustotal.com/)[^vt-passive-dns]
- [DNSDumpster](https://dnsdumpster.com/)
- [Netcraft - Search DNS](https://searchdns.netcraft.com/)

## ASN Enumeration

Refer to [ASN Enumeration]({{< ref "assets-discovery#asn-enumeration" >}})

## Subject Alternate Name (SAN)

Subject Alternative Name (SAN) is an extension to X.509
that allows additional values
to be associated
with an SSL certificate.
These values, or Names, include
email addresses, URIs, DNS names,
directory names,
and more.
[^openssl-san]

#### OpenSSL [^openssl]
```sh
true | openssl s_client -connect {{< param "war.rdomain" >}}:443 2>/dev/null | openssl x509 -noout -text  | perl -l -0777 -ne '@names=/\bDNS:([^\s,]+)/g; print join("\n", sort @names);'
```
{{<details "Parameters">}}
- `s_client`:  SSL/TLS client program.
- `x509`: output an [X.509 structure](https://en.wikipedia.org/wiki/X.509) instead of a certificate request.
- `-noout`: Inhibits the output of the encoded version of the parameters.
- `-text`: Print the certificate in human readable form.
{{</details>}}


## Rapid7 Forward DNS dataset

The dataset contains
the responses to DNS requests
for all forward DNS names
known by [Rapid7's Project Sonar](https://www.rapid7.com/research/project-sonar/).

The [Forward DNS dataset](https://sonardata.rapid7.com/sonar.fdns_v2/)
is no longer public.
It requires [commercial access](https://sonardata.rapid7.com/about/).


## Brute Force Enumeration

Useful Wordlists:

- Jhaddix's [all.txt](https://gist.github.com/jhaddix/86a06c5dc309d08580a018c66354a056)
- Daniel Miessler's [DNS Discovery](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS).
- [Commonspeak2](https://github.com/assetnote/commonspeak2-wordlists)

#### BBOT [^bbot]
BBOT's `dnsbrute` module downloads an [up-to-date list of public resolvers](https://github.com/blacklanternsecurity/public-dns-servers) by default.
For best results, run the full `subdomain-enum` preset, which also tries mutations of the subdomains it finds.
```sh
bbot -t {{< param "war.rdomain" >}} -m dnsbrute -c modules.dnsbrute.wordlist=./subdomains.txt
```
{{<details "Parameters">}}
- `-t`: Target domain(s).
- `-m`: Enable individual modules.
- `-c modules.dnsbrute.wordlist`: Custom wordlist, as a local file or URL (default: `subdomains-top1million-5000.txt`).
{{</details>}}

#### Amass [^amass]
```sh
amass enum -brute -w subdomains.txt -d {{< param "war.rdomain" >}}
amass subs -names -d {{< param "war.rdomain" >}} -o results.txt
```
{{<details "Parameters">}}
- `-brute`: Execute brute forcing after searches.
- `-w`: Path to wordlist file.
- `-d`: Domain names separated by commas.
- `-o`: Path to the text file containing terminal `stdout`/`stderr`.
{{</details>}}

#### massdns [^massdns]
```sh
./scripts/subbrute.py {{< param "war.rdomain" >}} subdomains.txt | ./bin/massdns -r ./lists/resolvers.txt -o S -w results.txt
```
{{<details "Parameters">}}
- `-r`: Text file containing DNS resolvers.
- `-o`: Flags for output formatting.
- `-w`: Write to the specified output file.
{{</details>}}

#### gobuster [^gobuster]
```sh
gobuster dns -t 30 -w subdomains.txt --domain {{< param "war.rdomain" >}}
```
{{<details "Parameters">}}
- `dns`: DNS subdomain bruteforcing mode.
- `--domain`: target domain. Before version 3.7, use `-d`.
- `-t <n>`: number of concurrent threads (default 10).
- `-w <wordlist>`: path to the wordlist.
{{</details>}}

## DNS

### Zone Transfer

DNS zone transfer is one mechanism
to replicate DNS databases across DNS servers.

{{<note>}}
Data transfer process
begins by the client
sending a AXFR query
to the server.
{{</note>}}

More under DNS Service Enumeration [Zone Transfers]({{< ref "dns#zone-transfer" >}})

#### dnsrecon [^dnsrecon]
```sh
dnsrecon -a -d {{< param "war.rdomain" >}}
```
{{<details "Parameters">}}
- `-a`: Perform AXFR with standard enumeration.
- `-d`: Domain.
{{</details>}}

#### dig

```sh
dig axfr @ns1.{{< param "war.rdomain" >}} {{< param "war.rdomain" >}}
```
{{<details "Parameters">}}
- `axfr`: initiate an *AXFR* zone transfer query.
- `@ns1.{{< param "war.rdomain" >}}`: name or IP of the server to query.
- `{{< param "war.rdomain" >}}`: name of the resource record that is to be looked up.
{{</details>}}


### CNAME Records

A Canonical NAME record (CNAME)
is a type of DNS record
that maps one domain name (an alias)
to another (the canonical name).

CNAMEs may reveal
an organization's sub-domains
and information about running services.

#### dig
```sh
dig +short CNAME www.{{< param "war.rdomain" >}}
```
{{<details "Parameters">}}
- `+short`: Provide a terse answer.
{{</details>}}

### Reverse DNS

A PTR record maps an IP address back to a name,
which may reveal other hosts of the same organization.

#### dig
```sh
dig +short -x `dig +short {{< param "war.rdomain" >}} | head -1`
```
{{<details "Parameters">}}
- `+short`: Provide a terse answer.
- `-x <addr>`: Simplified reverse lookups, for mapping addresses to names.
{{</details>}}

### SPF Records

A Sender Policy Framework record (SPF)
is a type of TXT DNS record
used as an email authentication method.
It specifies the mail servers
authorized to send emails for your domain.

SPF helps protect domains from spoofing.

{{<note>}}
Applications may have internal netblocks
listed in their SPF record.
{{</note>}}

#### dig
```sh
dig +short TXT {{< param "war.rdomain" >}}
```
{{<details "Parameters">}}
- `+short`: Provide a terse answer.
{{</details>}}

## HTTP Headers

### Content Security Policy (CSP)

The HTTP `Content-Security-Policy` response header
allows website administrators
to control resources the browser is allowed to load
for a given page.

{{<note>}}
There are deprecated forms of CSP headers,
they are `X-Content-Security-Policy` and `X-Webkit-CSP`
{{</note>}}

#### curl
```sh
curl -I -s -L https://www.maxrodrigo.com | grep -iE 'Content-Security|CSP'
```
{{<details "Parameters">}}
- `-I`: Fetch the headers only.
- `-s`: Quiet mode.
- `-L`: Follow 3XX redirections.
{{</details>}}

## Further Reading

- [How Certificate Transparency Works](https://certificate.transparency.dev/howctworks/)
- [The Art of Subdomain Enumeration](https://github.com/appsecco/the-art-of-subdomain-enumeration)
- [How AXFR Protocol Works](https://cr.yp.to/djbdns/axfr-notes.html)
- [OSINT Through Sender Policy Framework (SPF) Records](https://web.archive.org/web/2020/https://blog.rapid7.com/2015/02/23/osint-through-sender-policy-framework-spf-records/)

[^certificate-transparency]: “How CT Works.” Certificate Transparency, https://certificate.transparency.dev/howctworks/.
[^vt-passive-dns]: “VirusTotal += Passive DNS Replication .” VirusTotal Blog, https://blog.virustotal.com/2013/04/virustotal-passive-dns-replication.html.
[^openssl-san]: OpenSSL Foundation, Inc. “X509v3_config.” OpenSSL, https://www.openssl.org/docs/manmaster/man5/x509v3_config.html#Subject-Alternative-Name.
[^openssl]: OpenSSL Foundation, Inc. “/Docs/Manmaster/Man1/Openssl.Html.” OpenSSL.Org, https://www.openssl.org/docs/manmaster/man1/openssl.html.
[^forward-dns]: Rapid7. “Forward DNS · Rapid7/Sonar Wiki.” GitHub, https://github.com/rapid7/sonar/wiki/Forward-DNS.
[^gobuster]: Reeves, OJ. “GitHub - OJ/Gobuster.” GitHub, https://github.com/OJ/gobuster.
[^massdns]: blechschmidt. “GitHub - Blechschmidt/Massdns: A High-Performance DNS Stub Resolver for Bulk Lookups and Reconnaissance.” GitHub, https://github.com/blechschmidt/massdns.
[^dnsrecon]: darkoperator. “GitHub - Darkoperator/Dnsrecon: DNS Enumeration Script.” GitHub, https://github.com/darkoperator/dnsrecon.
[^subfinder]: “Subfinder: Fast Passive Subdomain Enumeration Tool.” GitHub, https://github.com/projectdiscovery/subfinder.
[^amass]: “GitHub - OWASP/Amass: In-Depth Attack Surface Mapping and Asset Discovery.” GitHub, https://github.com/owasp-amass/amass.
[^bbot]: “GitHub - blacklanternsecurity/bbot: OSINT automation for hackers.” GitHub, https://github.com/blacklanternsecurity/bbot.
