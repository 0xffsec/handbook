---
menu: "NetBIOS - 137 / 138 / 139"
title: "NetBIOS (Network Basic Input/Output System) Service Enumeration"
description: "What NetBIOS is, its ports (137, 138 and 139), how to enumerate it with nmblookup, nbtscan and Nmap, and the full table of NetBIOS suffixes."
weight: 137
---
# NetBIOS (Network Basic Input/Output System)

## At a Glance

{{<highlight>}}
**Default Port/s**:
- NetBIOS Name Service: UDP/137
- NetBIOS Datagram Service: UDP/138
- NetBIOS Session Service: TCP/139
{{</highlight>}}

NetBIOS allows applications and computers
to communicate over a local area network (LAN).

As an API,
NetBIOS relies on network protocols to communicate.
In modern networks,
NetBIOS runs over TCP/IP via the NetBIOS over TCP/IP protocol
or NBT.[^wiki-netbios]
NBT packets can be routed,
but the broadcasts used to find names
stay in the local network.

NetBIOS provides three distinct services:
- Name Service (NetBIOS-NS) for name registration and resolution.
- Datagram Distribution Service (NetBIOS-DGM) for connectionless communication.
- Session Service (NetBIOS-SSN) for connection-oriented communication.

{{<note>}}
[SMB]({{< ref "smb" >}}) can run **on top** of the NetBIOS Session Service, on TCP port 139.
It doesn't need NetBIOS:
modern Windows versions use TCP port 445 directly.
{{</note>}}

#### Name Service

On a NetBIOS network,
applications locate and identify each other
through their NetBIOS names.
NetBIOS Name Service serves much the same purpose as DNS does:
translate human-readable names to IP addresses.

NetBIOS names are 16 octets long,
however,
Microsoft limits the hostname to 15 characters
and reserves the 16th character
as a NetBIOS Suffix.
This suffix,
aka NetBIOS End Character (endchar),
describes the service or name record type.[^ms-names]
See [NetBIOS Suffixes](#netbios-suffixes-mcnab-nsa).

In NBT,
NetBIOS-NS runs on UDP port 137.
The standard also allows TCP port 137.[^rfc-1002]

#### Datagram Distribution Service

The Datagram service is an unreliable,
non-sequenced,
connectionless service.

Datagrams may be sent to a specific name
or explicitly broadcast.[^rfc-1001]
For example,
the Windows Computer Browser service uses it
to announce the computers on the network.[^ms-brws]

In NBT,
NetBIOS-DGM runs on UDP port 138.

#### Session Service

The Session service offers a reliable message exchange,
conducted between a pair of NetBIOS applications.
Sessions are full-duplex,
sequenced,
and reliable.[^rfc-1001]

It can carry [SMB]({{< ref "smb" >}}),
which handles authentication
and access to shared resources,
such as files and printers.
[NULL Sessions]({{< ref "smb#null-session" >}}) are also part of SMB.

In NBT,
NetBIOS-SSN runs on TCP port 139.

## Enumeration

#### nmblookup [^nmblookup]
```sh
nmblookup -A {{< param "war.rhost" >}}
```
{{<details "Parameters">}}
- `-A <ip>`: Interpret name as an IP Address and do a node status query on this address.
{{</details>}}

The output lists the names registered by the host,
with their [suffixes](#netbios-suffixes-mcnab-nsa):

```text
FILESRV         <00> -         B <ACTIVE>
FILESRV         <20> -         B <ACTIVE>
LAB             <00> - <GROUP> B <ACTIVE>
```

`FILESRV` is the computer name,
`<20>` means it registered as a file server,
and `LAB` is its domain or workgroup.

Find the IP address of a name on the local network:

```sh
nmblookup FILESRV
```

{{<note>}}
If the lookup fails,
Samba may have NetBIOS disabled,
as in Ubuntu 26.04.
Add `--option='disable netbios=no'`.
{{</note>}}

#### nbtscan [^nbtscan]
```sh
# scan a network
nbtscan {{< param "war.rcidr" >}}

# list all the names of a host
nbtscan -v -h {{< param "war.rhost" >}}
```
{{<details "Parameters">}}
- `-v`: Print all the names received from each host.
- `-h`: Print the service instead of the suffix. Only with `-v`.
- `-r`: Use local port 137, for very old hosts that only reply to it. Usually requires root.
{{</details>}}

#### [nbstat](https://nmap.org/nsedoc/scripts/nbstat.html) NSE Script
```sh
sudo nmap -sU -p 137 --script nbstat {{< param "war.rhost" >}}
```

{{<note>}}
Continue NetBIOS enumeration with [SMB]({{< ref "smb" >}}).
{{</note>}}

## NetBIOS Exploits Search

Refer to [Exploits Search]({{< ref "exploits-search">}})

## NetBIOS Suffixes [^mcnab-nsa]

The suffix is in hexadecimal.
The type is `U` for unique names
and `G` for group names, shared by several hosts.[^ms-suffixes]
Many of these services are no longer in use.

| Name                 | Suffix | Type | Service                                |
| -------------------- | ------ | ---- | -------------------------------------- |
| `<computername>`     | 00     | U    | Workstation                            |
| `<computername>`     | 01     | U    | Messenger                              |
| `[01][02]__MSBROWSE__[02]` | 01     | G    | Master Browser                         |
| `<computername>`     | 03     | U    | Messenger                              |
| `<computername>`     | 06     | U    | RAS Server                             |
| `<computername>`     | 1F     | U    | NetDDE                                 |
| `<computername>`     | 20     | U    | File Server                            |
| `<computername>`     | 21     | U    | RAS Client                             |
| `<computername>`     | 22     | U    | Microsoft Exchange Interchange         |
| `<computername>`     | 23     | U    | Microsoft Exchange Store               |
| `<computername>`     | 24     | U    | Microsoft Exchange Directory           |
| `<computername>`     | 30     | U    | Modem Sharing Server                   |
| `<computername>`     | 31     | U    | Modem Sharing Client                   |
| `<computername>`     | 43     | U    | SMS Clients Remote Control             |
| `<computername>`     | 44     | U    | SMS Administrators Remote Control Tool |
| `<computername>`     | 45     | U    | SMS Clients Remote Chat                |
| `<computername>`     | 46     | U    | SMS Clients Remote Transfer            |
| `<computername>`     | 4C     | U    | DEC Pathworks TCPIP                    |
| `<computername>`     | 42     | U    | McAfee Antivirus                       |
| `<computername>`     | 52     | U    | DEC Pathworks TCPIP                    |
| `<computername>`     | 87     | U    | Microsoft Exchange MTA                 |
| `<computername>`     | 6A     | U    | Microsoft Exchange IMC                 |
| `<computername>`     | BE     | U    | Network Monitor Agent                  |
| `<computername>`     | BF     | U    | Network Monitor Application            |
| `<username>`         | 03     | U    | Messenger                              |
| `<domain>`           | 00     | G    | Domain Name                            |
| `<domain>`           | 1B     | U    | Domain Master Browser                  |
| `<domain>`           | 1C     | G    | Domain Controllers                     |
| `<domain>`           | 1D     | U    | Master Browser                         |
| `<domain>`           | 1E     | G    | Browser Service Elections              |
| `<INet~Services>`    | 1C     | G    | IIS                                    |
| `<IS~computername>`  | 00     | U    | IIS                                    |
| `<computername>`     | [2B]   | U    | IBM Lotus Notes Server                 |
| `IRISMULTICAST`      | [2F]   | G    | IBM Lotus Notes                        |
| `IRISNAMESERVER`     | [33]   | G    | IBM Lotus Notes                        |
| `Forte_$ND800ZA`     | [20]   | U    | DCA IrmaLan Gateway Server Service     |

## Further Reading

- [Windows File Sharing: Facing the Mystery by Daniel Miessler](https://danielmiessler.com/blog/windowsfilesharing/)

[^wiki-netbios]: Contributors to Wikimedia projects. “NetBIOS - Wikipedia.” Wikipedia, the Free Encyclopedia, Wikimedia Foundation, Inc., 2 Feb. 2003, https://en.wikipedia.org/wiki/NetBIOS.
[^ms-names]: Deland-Han. “Name Computers, Domains, Sites, and OUs - Windows Server | Microsoft Docs.” Technical Documentation, API, and Code Examples | Microsoft Docs, https://learn.microsoft.com/en-us/troubleshoot/windows-server/active-directory/naming-conventions-for-computer-domain-site-ou.
[^ms-suffixes]: “NetBIOS Suffixes (16th Character of the NetBIOS Name).” Microsoft Support, archived 28 Dec. 2011, https://web.archive.org/web/20111228160247/http://support.microsoft.com/kb/163409.
[^ms-brws]: “[MS-BRWS]: Common Internet File System (CIFS) Browser Protocol.” Microsoft Learn, https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-brws/3cfbad92-09b3-4abc-808f-c6f6347d5677.
[^mcnab-nsa]: McNab, Chris. Network Security Assessment. “O’Reilly Media, Inc.,” 2007, p. 195.
[^rfc-1001]: “RFC 1001 - Protocol Standard for a NetBIOS Service on a TCP/UDP Transport: Concepts and Methods.” IETF Tools, https://www.rfc-editor.org/rfc/rfc1001.
[^rfc-1002]: “RFC 1002 - Protocol Standard for a NetBIOS Service on a TCP/UDP Transport: Detailed Specifications.” RFC Editor, https://www.rfc-editor.org/rfc/rfc1002.
[^nmblookup]: “Nmblookup.” Samba - Opening Windows to a Wider World, https://www.samba.org/samba/docs/current/man-html/nmblookup.1.html.
[^nbtscan]: “Nbtscan: Scan Networks Searching for NetBIOS Information.” GitHub, https://github.com/resurrecting-open-source-projects/nbtscan.
