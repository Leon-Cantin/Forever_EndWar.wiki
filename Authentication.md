# Authentication
Before being able to see theater of war screen, we must go through a few screens. 

## 1. CD-Key
The first screen asks for a CD-Key. Right now you can get one from the Uplay version.
Format: XXX-XXXX-XXXX-XXXX-XXXX

## 2. Log-in
When you hit log in, listening in wireshark you can see 3 DNS trying to be resolved.
* stun.ncsa.ubi.com
* stun.emea.ubi.com
* stun.apac.ubi.com

They resolve to the ip **203.132.25.38** which is not responding anymore.

You can check your DNS cache with `ipconfig /displaydns` and you can clear it with `ipconfig /flushdns`

Useful filter to view traffic in wireshark:
`( ip.src == 192.168.1.102 && udp.port == 53 )|| ip.dst==203.132.25.38 || ip.src==203.132.25.38`

Those 3 domain names are referenced in the same place in the code.

A local DNS file can be modified to redirect the game to another server.

The function at 0x11b4dc50 bdIPDiscoveryClient::startDiscovery is the one sending sending the first 3 bytes 0x1c0200 (0x1x0002) then the pump function retries.

* bdNetImpl::Pump tries to resolve and test the NAT of all 3 FQDN added.
 * bdIPDiscoveryClient::Pump tries up to 5 time to discover the IP. The server contacted should send a packet that looks like this:
| 1 byte of something | 2 bytes that could be the number 2 | 4 bytes IP |
