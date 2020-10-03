Welcome to the Juniper-srx-configuration-guide wiki!

**Checking arp**
jcluser@vSRX1> show arp 
===========================================================================================
**Checking security zones**
jcluser@vSRX1> show security zones 
===========================================================================================
**Checking security policy**

jcluser@vSRX1> show security policies                       
Default policy: deny-all
Pre ID default policy: permit-all
From zone: trust, To zone: trust
  Policy: default-permit, State: enabled, Index: 4, Scope Policy: 0, Sequence number: 1
    Source addresses: any
    Destination addresses: any
    Applications: any
    Action: permit
From zone: trust, To zone: untrust
  Policy: default-permit, State: enabled, Index: 5, Scope Policy: 0, Sequence number: 1
    Source addresses: any
    Destination addresses: any
    Applications: any
    Action: permit

jcluser@vSRX1> 
  Last flapped   : 
=========================================================================================
We can see in security policies that everything is permitted

So I will got the host in untrust zone & telnet to the host in truse zone over port 22
Editing Security policy to restricting it to ping , www  & https






