https://tools.ietf.org/html/rfc6763


# Abstract
This document specifies How DNS resource records are named and structured to facilitate service discovery.
Given a type of service that a client is looking for, and a domain in which that client is looking for that service,
this mechanism allows clients to discover a list of named instances of the desired service, using standard DNS queries.
This mechanism is referred to as DNS-based Service Discovery or DNS-SD.

# 1. Introduction
A particular service instance can be described using
* A DNS SRV<br>
The SRV record has a name of the form '\<Instance\>.\<Service\>.\<Domain>\' and gives the target host and port where the service instance can be 
reached.
Example: If a SRV-cognizant LDAP client wants to discover a LDAP server that supports TCP protocol and provides LDAP service for the domain example.com., it does a lookup of _ldap._tcp.example.com<br>
`=     lo IPv4 iR-ADV 4545/4551 UFR II                       _uscan._tcp          local`<br>
   `hostname = [u2004g.local]`<br>
   `address = [127.0.0.1]`<br>
   `port = [60000]`<br><br>
`=     lo IPv4 iR-ADV 4545/4551 UFR II                       Internet Printer     local`<br>
   `hostname = [u2004g.local]`<br>
   `address = [127.0.0.1]`<br>
   `port = [60000]`<br>
   `txt = ["rfo=ipp/faxout" "Fax=T" "Duplex=T" "PaperMax=tabloid-A3" "URF=CP255,DM1,PQ4,RS300,W8-16,FN3-4-20-21-22-23-28-29-30-31-8-10-93-5-74-75-76-77-82-83-84-85,IS1-4,OB10-42-40-41-43,V1.4" "pdl=application/octet-stream,image/urf,image/jpeg,application/pdf" "product=(iR-ADV 4545/4551)" "ty=iR-ADV 4545/4551" "note=qa11" "Color=F" "kind=document,envelope,postcard" "mopria-certified=2.0" "UUID=0fabc07e-30fd-391d-4bbb-00a953485c6d" "adminurl=http://127.0.0.1:60000/rps/airprint" "qtotal=1" "txtvers=1" "priority=60" "usb_MDL=iR-ADV 4545/4551 UFR II" "usb_MFG=Canon" "rp=ipp/print"]`<br><br>
"pdl-datastream"<br>
Many printer vendors send their own proprietary page description language (PDL) data over a TCP connection to TCP port 9100, herein referred to generically as the "pdl-datastream" protol
`= enp1s0 IPv4 Canon MF745C/746                              PDL Printer          local`<br>
   `hostname = [Canoncf9d6c.local]`<br>
   `address = [172.16.9.44]`<br>
   `port = [9100]`<br>
   `txt = ["UUID=6d4ff0ce-6b11-11d8-8020-f4a997cf9d6c" "PaperMax=legal-A4" "Punch=0" "Staple=F" "Sort=F" "Collate=F" "Bind=F" "PaperCustom=T" "Duplex=T" "Copies=T" "Color=T" "TBCP=F" "Binary=F" "Transparent=F" "usb_MDL=MF745C/746C" "usb_MFG=Canon" "adminurl=http://Canoncf9d6c.local:80/airprint.html" "pdl=application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf" "product=(CNMF745C/746C)" "ty=Canon MF745C/746C" "priority=20" "qtotal=1" "note=dev" "txtvers=1"]`<br><br>
LPD Printer<br>
`= enp1s0 IPv4 Canon MF745C/746                              UNIX Printer         local`<br>
   `hostname = [Canoncf9d6c.local]`<br>
   `address = [172.16.9.44]`<br>
   `port = [515]`<br>
   `txt = ["UUID=6d4ff0ce-6b11-11d8-8020-f4a997cf9d6c" "PaperMax=legal-A4" "Punch=0" "Staple=F" "Sort=F" "Collate=F" "Bind=F" "PaperCustom=T" "Duplex=T" "Copies=T" "Color=T" "TBCP=F" "Binary=F" "Transparent=F" "usb_MDL=MF745C/746C" "usb_MFG=Canon" "adminurl=http://Canoncf9d6c.local:80/airprint.html" "pdl=application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf" "product=(CNMF745C/746C)" "ty=Canon MF745C/746C" "priority=30" "qtotal=1" "note=dev" "txtvers=1"]`<br><br>
IPPS Printer<br>
`= enp1s0 IPv4 Canon MF745C/746                              _ipps._tcp           local`<br>
    `hostname = [Canoncf9d6c.local]`<br>
    `address = [172.16.9.44]`<br>
    `port = [10443]`<br>
    `txt = ["mopria-certified=1.3" "print_wfds=T" "rfo=ipp/faxout" "kind=document,envelope,postcard" "URF=ADOBERGB24,CP255,DM1,PQ4,RS300,SRGB24,W8-16,FN3,IS1-4,OB10-40,V1.4" "Fax=T" "Scan=T" "TLS=1.2" "usb_CMD=LIPSLX,CPCA" "UUID=6d4ff0ce-6b11-11d8-8020-f4a997cf9d6c" "PaperMax=legal-A4" "Punch=0" "Staple=F" "Sort=F" "Collate=F" "Bind=F" "PaperCustom=T" "Duplex=T" "Copies=T" "Color=T" "TBCP=F" "Binary=F" "Transparent=F" "usb_MDL=MF745C/746C" "usb_MFG=Canon" "adminurl=http://Canoncf9d6c.local:80/airprint.html" "pdl=application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf" "product=(CNMF745C/746C)" "ty=Canon MF745C/746C" "priority=10" "qtotal=1" "note=dev" "rp=ipp/print" "txtvers=1"]`<br><br>
`= enp1s0 IPv4 Canon MF745C/746                              Web Site             local`<br>
   `hostname = [Canoncf9d6c.local]`<br>
   `address = [172.16.9.44]`<br>
   `port = [80]`<br>
   `txt = ["path=/"]`<br><br>
`= enp1s0 IPv4 Canon MF745C/746                              _scanner._tcp        local`<br>
   `hostname = [Canoncf9d6c.local]`<br>
   `address = [172.16.9.44]`<br>
   `port = [80]`<br>
   `txt = ["scannerAvailable=1" "mdl=MF745C/746C" "mfg=Canon" "UUID=f4a997cf9d6c" "ty=Canon MF745C/746C" "adminurl=http://Canoncf9d6c.local:80/airprint.html" "note=dev" "txtvers=1"]`<br><br>
eSCL Scanner<br>
`= enp1s0 IPv4 Canon MF745C/746                              _uscan._tcp          local`<br>
   `hostname = [Canoncf9d6c.local]`<br>
   `address = [172.16.9.44]`<br>
   `port = [80]`<br>
   `txt = ["usb_MFG=Canon" "mopria-certified-scan=1.2" "duplex=T" "is=platen,adf" "UUID=6d4ff0ce-6b11-11d8-8020-f4a997cf9d6c" "cs=color,grayscale" "pdl=application/octet-stream,application/pdf,image/jpeg" "representation=http://Canoncf9d6c.local/en/media/dev_icon_128x128.png" "adminurl=http://Canoncf9d6c.local:80/airprint.html" "rs=eSCL" "vers=2.63" "note=dev" "ty=Canon MF745C/746C" "txtvers=1"]`<br><br>
IPP Printer<br>
`= enp1s0 IPv4 Canon MF745C/746                              Internet Printer     local`<br>
   `hostname = [Canoncf9d6c.local]`<br>
   `address = [172.16.9.44]`<br>
   `port = [631]`<br>
   `txt = ["mopria-certified=1.3" "print_wfds=T" "rfo=ipp/faxout" "kind=document,envelope,postcard" "URF=ADOBERGB24,CP255,DM1,PQ4,RS300,SRGB24,W8-16,FN3,IS1-4,OB10-40,V1.4" "Fax=T" "Scan=T" "TLS=1.2" "usb_CMD=LIPSLX,CPCA" "UUID=6d4ff0ce-6b11-11d8-8020-f4a997cf9d6c" "PaperMax=legal-A4" "Punch=0" "Staple=F" "Sort=F" "Collate=F" "Bind=F" "PaperCustom=T" "Duplex=T" "Copies=T" "Color=T" "TBCP=F" "Binary=F" "Transparent=F" "usb_MDL=MF745C/746C" "usb_MFG=Canon" "adminurl=http://Canoncf9d6c.local:80/airprint.html" "pdl=application/octet-stream,image/urf,image/pwg-raster,image/jpeg,application/pdf" "product=(CNMF745C/746C)" "ty=Canon MF745C/746C" "priority=10" "qtotal=1" "note=dev" "rp=ipp/print" "txtvers=1"]`<br>

* A DNS TXT<br>
The DNS TXT record of the same name gives additional information about this instance, in a structured form using key/value pairs.<br>
A DNS TXT record can be up to 65535 (0XFFFF) bytes long. Te total length is indicated by the length given in the source record header in the DNS message.<br>
When using Multicast DNS, the maximum packet size is 9000 bytes, including the IP header, UDP header, and DNS message header, which impose an upper limit on the size of TXT records of about 8900 bytes.<br>
The intention of DNS-SD TXT records is to convey a small amount of useful additional information about a device.


* DNS PTR<br>
A client discovers the list of available instances of a given service type using a query for a DNS PTR record with a name of the form "\<Service\>.\<Domain\>" which returns a set of zero or more names, which are the names of the aforementioned DNS SRV/TXT record pairs.<br>
`+     lo IPv4 iR-ADV 4545/4551 UFR II                       _uscan._tcp          local`<br>
`+     lo IPv4 iR-ADV 4545/4551 UFR II                       Web Site             local`<br>
`+     lo IPv4 iR-ADV 4545/4551 UFR II                       Internet Printer     local`<br>
`+     lo IPv4 iR-ADV 4545/4551 UFR II                       UNIX Printer         local`<br><br>
PTR records giving Service Instance Names of the form <br>
Service Instance Name = \<Instance\>.\<Service\>.\<Domain\><br>
Instance Name: Is a user-friendly name consisting of arbitrary Net-Unicode text.<br>
Service Names: The first label of the pair is an underscore character followed by the Service Name. The second label is either "_tcp" or "_udp".<br>
Domain Names:It may be "local." meaning "link-local Multicast DNS" or it may be a conventional Unicast DNS domain name, such as "ietf.org."

When used with Multicast DNS, DNS-SD can provide zero-configuration operation -- just connect a DNS-SD/mDNS device, and **its services are advertised** (meaningful?) on the local link with no further user interaction.

# 2. Design Goals
Of the many properties a good service discovery protocol needs to have, three of particular importance are:
1. The ability to query for services of a certain type in a certain logic domain, and receive in response a list of named instance. (network browsing or "Service Instance Enumeration")
1. Given a particular named instance, the ability to efficiently resolve that instance name to the required information a client needs to actually use the service, i.e., IP address and port number, at the very least (Service Instance Resolution)
1. Instance names should be relatively persistent.