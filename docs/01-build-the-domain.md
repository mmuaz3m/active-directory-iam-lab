# Phase 1: Building the Domain

Built on 9 October 2026.

The first job was to give Falcon Tiles a directory to live in. By the end of this phase I had a Windows Server 2025 domain controller running "falcontiles.internal", and a Windows 11 workstation joined to it that employees could sign in to with domain accounts.

## Planning

A few decisions up front shaped the rest of the build:

- **Desktop Experience over Server Core.** Core is lighter, but I wanted Server Manager and Active Directory Users and Computers available, since that's how most helpdesk teams work day to day.
- **Standard edition.** Nothing in Datacenter is useful for a 10-person company.
- **"falcontiles.internal" as the domain name.** .internal is reserved for private networks, so it can never clash with a real website. I avoided .local because it conflicts with mDNS on Apple and some Linux devices.
- **Static IPs and no DHCP.** The domain controller has to keep the same address, and every machine finds the domain through its DNS.

Addressing plan for the lab network:

| Machine | IP address |
| --- | --- |
| Gateway (VirtualBox) | 10.0.60.1 |
| DXB-DC01 | 10.0.60.10 |
| DXB-WS01 | 10.0.60.20 |
| DXB-IAM01 (Phase 5) | 10.0.60.30 |

## Setting up the domain controller

### 1.1 Lab network

I created a NAT Network in VirtualBox called `IAMLab` on 10.0.60.0/24 and turned DHCP off.

![IAMLab NAT network with DHCP disabled](../images/phase1/1-01-nat-network.png)

DHCP is unticked, so nothing on this network gets an address unless I assign one.

### 1.2 Server install

The VM got 60 GB of disk and was attached to `IAMLab`.

![DXB-DC01 virtual machine settings](../images/phase1/1-02-dc01-vm.png)

During setup, the installer highlights Server Core first. I picked Standard Evaluation (Desktop Experience) instead.

![Choosing Standard Evaluation (Desktop Experience)](../images/phase1/1-02-select-edition.png)

### 1.3 Static IP and DNS

I checked the adapter name first, then set the address and pointed DNS at the server itself, since it was about to become the DNS server for the domain.

```powershell
Get-NetAdapter
```

![The network adapter is named Ethernet](../images/phase1/1-03-get-netadapter.png)

The adapter is called `Ethernet` and it's up, so that's the name used below.

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.60.10 -PrefixLength 24 -DefaultGateway 10.0.60.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 127.0.0.1
ipconfig /all
```

![Static IP 10.0.60.10, gateway 10.0.60.1 and DNS 127.0.0.1](../images/phase1/1-03-ipconfig.png)

The output shows 10.0.60.10 with gateway 10.0.60.1, DNS on 127.0.0.1, and DHCP disabled. The host name is still the random one Windows generated, which I fixed next.

### 1.4 Rename

Renaming a domain controller after promotion is painful, so I did it beforehand. The name follows a location-role-number pattern: DXB for the Dubai office, DC for domain controller.

```powershell
Rename-Computer -NewName DXB-DC01 -Restart
hostname
```

![Hostname is DXB-DC01](../images/phase1/1-04-hostname.png)

### 1.5 Active Directory role

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

![AD DS role installed](../images/phase1/1-05-adds-installed.png)

This only installs the software. The server doesn't become a domain controller until the next step.

### 1.6 Creating the domain

```powershell
Install-ADDSForest -DomainName "falcontiles.internal" -DomainNetbiosName "FALCONTILES" -InstallDns
```

The promotion asked for a Directory Services Restore Mode password, which went into my password manager, and then rebooted the server. When it came back, the sign-in screen offered a domain account:

![Domain sign-in as FALCONTILES\Administrator](../images/phase1/1-06-domain-signin.png)

I shut the VM down and took a snapshot so I'd have a clean restore point before building on top of it.

![Snapshot phase1-dc-promoted](../images/phase1/1-06-snapshot.png)

### 1.7 Health check

```powershell
Get-ADDomain
Get-Service ADWS, KDC, Netlogon, DNS
```

```text
DNSRoot      : falcontiles.internal
NetBIOSName  : FALCONTILES
DomainMode   : Windows2025Domain
PDCEmulator  : DXB-DC01.falcontiles.internal

Status   Name      DisplayName
Running  ADWS      Active Directory Web Services
Running  DNS       DNS Server
Running  KDC       Kerberos Key Distribution Center
Running  Netlogon  Netlogon
```

The domain names are correct and all four core services are running.

### 1.8 DNS forwarder

Pointing the server at itself meant it could only resolve "falcontiles.internal". A forwarder sends everything else out to a public resolver.

```powershell
Add-DnsServerForwarder -IPAddress 1.1.1.1
Resolve-DnsName microsoft.com
```

## Setting up the workstation

### 1.9 Windows 11 install

The workstation VM got 64 GB of disk with EFI, Secure Boot and TPM 2.0 enabled, since Windows 11 won't install without them.

The lab network has no DHCP, so setup couldn't get online. I used "I don't have internet" to continue with a local account.

![Windows 11 setup with no internet connection](../images/phase1/1-09-no-network.png)

### 1.10 Static IP

This time DNS points at the domain controller, because that's how the workstation finds the domain.

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet" -IPAddress 10.0.60.20 -PrefixLength 24 -DefaultGateway 10.0.60.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet" -ServerAddresses 10.0.60.10
```

### 1.11 Testing before the join

Most failed domain joins come down to DNS, so I checked name resolution and LDAP before trying.

```powershell
Resolve-DnsName falcontiles.internal
Test-NetConnection DXB-DC01 -Port 389
```

The domain resolved to 10.0.60.10, and port 389 answered.

### 1.12 Joining the domain

```powershell
Add-Computer -DomainName falcontiles.internal -NewName DXB-WS01 -Credential FALCONTILES\Administrator -Restart
```

### 1.13 Confirming the join

Back on the domain controller:

```powershell
Resolve-DnsName falcontiles.internal
hostname
whoami
Get-ADComputer DXB-WS01
```

![The domain resolves to 10.0.60.10 and DXB-WS01 is an enabled computer account](../images/phase1/1-13-join-verified.png)

DXB-WS01 now exists in Active Directory as an enabled computer account, so the join worked.

## Issues along the way

Not everything went smoothly:

- **Terminal wouldn't open** after installing Guest Additions (error `0xd000003a`). A restart was pending. Opening Windows PowerShell directly as administrator worked in the meantime.
- **I ran a workstation command on the domain controller.** The VM windows look almost identical. It did no harm, since a DC pointing DNS at its own IP is valid, but since then I run "hostname" before anything else.
- **The DC hung on "Restarting" for over 20 minutes.** Host memory was at 94% with both VMs running. I powered it off, dropped the DC to 3 GB of RAM and closed background apps on the laptop.
- **The Windows 11 VM wouldn't boot the installer.** The "press any key to boot from CD" prompt timed out. I booted the DVD from the EFI Boot Manager instead.
- **"Get-ADComputer" didn't work on the workstation.** That's expected: the AD management tools only live on the domain controller.

## Takeaways

- A domain controller needs a fixed IP and has to be the DNS server for every machine in the domain.
- If a domain join fails, check DNS first.
- On a 16 GB laptop, only run the VMs you actually need for the task at hand.
