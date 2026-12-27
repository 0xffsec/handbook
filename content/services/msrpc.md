---
menu: "MSRPC - 135 / 593"
title: "MSRPC (Microsoft Remote Procedure Call) Service Enumeration"
description: "What MSRPC is, the ports it uses (135 and 593), and how to enumerate it with rpcdump, rpcmap, samrdump and rpcclient."
weight: 135
---
# MSRPC (Microsoft Remote Procedure Call)

## At a Glance

{{<highlight>}}
**Default Ports**:
- RPC Endpoint Mapper: 135
- RPC over HTTP: 593
- Services with dynamic ports: 49152-65535
{{</highlight>}}

MSRPC (Microsoft Remote Procedure Call)
is an interprocess communication (IPC) mechanism
that lets a program call functions in another process.
That process can be on the same computer,
on the local network (LAN),
or across the Internet.
Its purpose is to
provide a common interface
between applications.

Within Windows environments,
many server applications
are exposed via RPC.

The Microsoft RPC mechanism
uses other IPC mechanisms,
such as named pipes,
[NetBIOS]({{< ref "netbios" >}})
or Winsock,
to establish communications
between the client and the server.
Along with `IPC$` transport,
TCP, UDP, and HTTP
are used to provide access to services.

Port 135 is the starting point.
The endpoint mapper listening on it
tells clients which port or named pipe
each service is using,
often a dynamic TCP port.[^ms-ports]

{{< figure src="/images/msrpc.png" alt="MSRPC" title="Source: Network Security Assesment 3rd Edition." >}}

The RPC locator service
works much like the RPC portmapper service
found in Unix environments.[^ms-rpc]

## Enumeration

You can query the RPC locator service
and individual RPC endpoints
to catalog services running over
TCP, UDP, HTTP, and SMB (via named pipes).

Each returned IFID value
represents an RPC service.
See [Notable RPC Interfaces](#notable-rpc-interfaces-oreilly-net-assesment).

By default, `impacket`
will try to match them
with a list of well known endpoints.
[^oreilly-net-assesment]

#### impacket `rpcdump.py` [^impacket]

Dump the list of RPC endpoints.

```sh
rpcdump.py {{< param "war.rhost" >}}
```
{{<details "Parameters">}}
- `target`: `[[domain/]username[:password]@]address`
- `-port <port>`: Destination port: 135, 139, 443, 445 or 593. Default: 135.
{{</details>}}

#### impacket `samrdump.py` [^impacket]

List system user accounts,
available resource shares
and other sensitive information
exported through the SAMR (Security Account Manager Remote) interface.

```sh
samrdump.py {{< param "war.rhost" >}}
```
{{<details "Parameters">}}
- `target`: `[[domain/]username[:password]@]address`
- `-port <port>`: Destination port: 139 or 445. Default: 445.
{{</details>}}

#### impacket `rpcmap.py` [^impacket]

List the interfaces listening behind a single endpoint.

```sh
rpcmap.py 'ncacn_ip_tcp:{{< param "war.rhost" >}}[135]'
```
{{<details "Parameters">}}
- `stringbinding`: Protocol, address and endpoint to connect to.
- `-brute-uuids`: Try known interface UUIDs, even if the server lists its own.
- `-auth-rpc`: `[domain/]username[:password]`
{{</details>}}

#### [msrpc-enum](https://nmap.org/nsedoc/scripts/msrpc-enum.html) NSE Script
```sh
nmap -p 445 -Pn --script msrpc-enum {{< param "war.rhost" >}}
```

{{<note>}}
The script connects over SMBv1,
which Windows [doesn't install by default](https://learn.microsoft.com/en-us/windows-server/storage/file-server/troubleshoot/smbv1-not-installed-by-default-in-windows) since 2017.
If it fails with `Could not negotiate a connection`,
use `rpcdump.py` instead.
{{</note>}}

## Query RPC

The `rpcclient` can be used to interact with
individual RPC endpoints via named pipes.
Old Windows systems
and misconfigured domain controllers
may allow this over anonymous
([Null Session]({{< ref "smb#null-session">}})) access.
Since Windows 10 version 1607 and Windows Server 2016,
only local administrators can query SAMR remotely by default,
except on domain controllers.[^ms-samr]

{{<note>}}
If null session access
is not permitted,
a valid username and password must be provided.
{{</note>}}

#### rpcclient [^rpcclient]
```sh
rpcclient -U "" -N {{< param "war.rhost" >}}
```
{{<details "Parameters">}}
- `-U`: Set the network username.
- `-N`: Don't ask for a password.
{{</details>}}

With credentials, running a single command:

```sh
rpcclient -U "domain/username%password" {{< param "war.rhost" >}} -c "enumdomusers"
```

Commands that you can issue to SRVSVC, SAMR, LSARPC, and LSARPC-DS.[^oreilly-net-assesment]

| Command               | Interface | Description                                   |
|-----------------------|-----------|-----------------------------------------------|
| `srvinfo`             | SRVSVC    | Get the server version and platform.          |
| `netshareenumall`     | SRVSVC    | List all shares.                              |
| `queryuser`           | SAMR      | Retrieve user information.                    |
| `querygroup`          | SAMR      | Retrieve group information.                   |
| `querydominfo`        | SAMR      | Retrieve domain information.                  |
| `querydispinfo`       | SAMR      | List users with their descriptions.           |
| `enumdomusers`        | SAMR      | Enumerate domain users.                       |
| `enumdomgroups`       | SAMR      | Enumerate domain groups.                      |
| `createdomuser`       | SAMR      | Create a domain user.                         |
| `deletedomuser`       | SAMR      | Delete a domain user.                         |
| `lsaquery`            | LSARPC    | Get the domain name and SID.                  |
| `lookupnames`         | LSARPC    | Look up usernames to SID values.              |
| `lookupsids`          | LSARPC    | Look up SIDs to usernames (RID cycling).      |
| `lsaaddacctrights`    | LSARPC    | Add rights to a user account.                 |
| `lsaremoveacctrights` | LSARPC    | Remove rights from a user account.            |
| `dsroledominfo`       | LSARPC-DS | Get primary domain information.               |
| `dsenumdomtrusts`     | LSARPC-DS | Enumerate trusted domains within an AD forest.|

## Notable RPC Interfaces [^oreilly-net-assesment]

**IFID**: 12345778-1234-abcd-ef00-0123456789ab\
**Named Pipe**: `\pipe\lsarpc`\
**Description**: LSA interface, used to enumerate users.

**IFID**: 3919286a-b10c-11d0-9ba8-00c04fd92ef5\
**Named Pipe**: `\pipe\lsarpc`\
**Description**: LSA Directory Services (DS) interface, used to enumerate domains and trust relationships.

**IFID**: 12345778-1234-abcd-ef00-0123456789ac\
**Named Pipe**: `\pipe\samr`\
**Description**: LSA SAMR interface, used to access public SAM database elements (e.g., usernames) and brute-force user passwords.

**IFID**: 1ff70682-0a51-30e8-076d-740be8cee98b\
**Named Pipe**: `\pipe\atsvc`\
**Description**: Task scheduler (legacy AT service), used to remotely execute commands.

**IFID**: 86d35949-83c9-4044-b424-db363231fd0c\
**Named Pipe**: `\pipe\atsvc`\
**Description**: Task scheduler (current interface), used to remotely create and run tasks.


**IFID**: 338cd001-2244-31f1-aaaa-900038001003\
**Named Pipe**: `\pipe\winreg`\
**Description**: Remote registry service, used to access and modify the system registry.


**IFID**: 367abb81-9844-35f1-ad32-98f038001003\
**Named Pipe**: `\pipe\svcctl`\
**Description**: Service control manager, used to remotely start and stop services and execute commands.


**IFID**: 4b324fc8-1670-01d3-1278-5a47bf6ee188\
**Named Pipe**: `\pipe\srvsvc`\
**Description**: Server service, used to list shares, sessions and server information.


**IFID**: 4d9f4ab8-7d1c-11cf-861e-0020af6e7c57\
**Named Pipe**: `\pipe\epmapper`\
**Description**: DCOM interface, used for brute-force password grinding and information gathering via WMI.

## Further Reading

- [Impacket](https://github.com/fortra/impacket)
- [Remote Procedure Call | Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/rpc/rpc-start-page)

[^ms-rpc]: “How RPC Works: Remote Procedure Call (RPC).” Technical Documentation, API, and Code Examples | Microsoft Docs, https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2003/cc738291(v=ws.10)?redirectedfrom=MSDN.
[^oreilly-net-assesment]: McNab, Chris. Network Security Assessment, 3rd Edition. O’Reilly Media, Inc., 2016.
[^impacket]: “Impacket.” GitHub, https://github.com/fortra/impacket.
[^rpcclient]: “Rpcclient.” Samba, https://www.samba.org/samba/docs/current/man-html/rpcclient.1.html.
[^ms-ports]: “Service Overview and Network Port Requirements for Windows.” Microsoft Learn, https://learn.microsoft.com/en-us/troubleshoot/windows-server/networking/service-overview-and-network-port-requirements.
[^ms-samr]: “Network Access: Restrict Clients Allowed to Make Remote Calls to SAM.” Microsoft Learn, https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/network-access-restrict-clients-allowed-to-make-remote-sam-calls.
