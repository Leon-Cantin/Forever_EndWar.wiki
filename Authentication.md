# Authentication
Before being able to see theater of war screen, we must go through a few screens. 

## 1. CD-Key
The first screen asks for a CD-Key. Right now you can get one from the Uplay version.
Format: XXX-XXXX-XXXX-XXXX-XXXX

## 2. Log-in
### 1. Initial resolve
When you hit log-in the game tries to resolve these 3 hostnames to try and fetch the IP of some server.
* stun.ncsa.ubi.com
* stun.emea.ubi.com
* stun.apac.ubi.com

They resolve to the ip **203.132.25.38** which is not responding anymore.

Those 3 domain names are referenced in the same place in the code.

A local DNS file can be modified to redirect the game to another server.

### checking DNS resolves
You can check your DNS cache with `ipconfig /displaydns` and you can clear it with `ipconfig /flushdns`

Useful filter to view traffic in wireshark:
`( ip.src == 192.168.1.102 && udp.port == 53 )|| ip.dst==203.132.25.38 || ip.src==203.132.25.38`

### 2.Getting some IP
An exchange happen between those servers and the client to get some IP and test the NAT

The function at 0x11b4dc50 bdIPDiscoveryClient::startDiscovery is the one sending sending the first 3 bytes 0x1c0200 (0x1x0002) then the pump function retries.

* bdNetImpl::Pump tries to resolve and test the NAT of all 3 FQDN added.
 * bdIPDiscoveryClient::Pump tries up to 5 time to discover the IP. The server contacted should send a packet that looks like this:
| 1 byte of something | 2 bytes that could be the number 2 | 4 bytes IP |

The client keeps on sending keep alives then.

### 3.Getting some more servers
The game tries to resolve **gconnect.ubi.com (203.132.26.155)** to fetch a file through http containing:

``` HTML
<body>
   <response xmlns="">
      <authenticationserver>
         <value>lb-agora.ubisoft.com:3081</value>
      </authenticationserver>
      <createaccount>
         <value>https://secure.ubi.com/login/CreateUser.aspx?lang=%s</value>
      </createaccount>
      <gatorauthserviceactivity>
         <value>UGC_ENDWAR_PC</value>
      </gatorauthserviceactivity>
      <gatorauthservicehost>
         <value>secure.ubi.com</value>
      </gatorauthservicehost>
      <gatorauthserviceport>
         <value>443</value>
      </gatorauthserviceport>
      <gatorauthserviceuri>
         <value>https://secure.ubi.com/gatorservice/AuthenticationServiceSSL.svc</value>
      </gatorauthserviceuri>
      <gatorconfigserviceuri>
         <value>https://secure.ubi.com/gatorservice/ConfigService.svc</value>
      </gatorconfigserviceuri>
      <gatorcontentserviceuri>
         <value>https://secure.ubi.com/gatorservice/ContentService.svc</value>
      </gatorcontentserviceuri>
      <gatorservicehost>
         <value>secure.ubi.com</value>
      </gatorservicehost>
      <gatorserviceport>
         <value>443</value>
      </gatorserviceport>
      <gatortransferserviceuri>
         <value>https://gatorservice.ubi.com/TransferService.svc</value>
      </gatortransferserviceuri>
      <gatoruserserviceuri>
         <value>https://secure.ubi.com/gatorservice/GatorUserService.svc</value>
      </gatoruserserviceuri>
      <lobbyserver>
         <value>lb-lsg-prod.ubisoft.com:3103</value>
      </lobbyserver>
      <lobbyservercustom>
         <value>lb-endwar-prod.ubisoft.com:3103</value>
      </lobbyservercustom>
      <mmpauthenticationserver>
         <value>lb-agora.ubisoft.com:3081</value>
      </mmpauthenticationserver>
      <mmpcustomtitleid>
         <value>0x2798</value>
      </mmpcustomtitleid>
      <mmptitleid>
         <value>0x2798</value>
      </mmptitleid>
      <serialname>
         <value>ENDWARPC</value>
      </serialname>
      <umproductid>
         <value>PL-TCX_F-TCX_SF-TCXPC</value>
      </umproductid>
      <umstsservername>
         <value>uts.ubi.com</value>
      </umstsservername>
      <umstsserverport>
         <value>80</value>
      </umstsserverport>
      <umtypeid>
         <value>GAME</value>
      </umtypeid>
      <umutsservername>
         <value>uts.ubi.com</value>
      </umutsservername>
      <umutsserverport>
         <value>80</value>
      </umutsserverport>
   </response>
</body>
```

This file contains a few FQDN that the game tries to resolve
* lb-lsg-prod.ubisoft.com (203.132.25.36) port 3103
* lb-agora.ubisoft.com (203.132.25.35) port 3081

other FQDN of note though not yet seen queried:
* lb-endwar-prod.ubisoft.com (216.98.48.61) port 3103

Command to follow all of this in wireshark
`ip.dst==203.132.26.155 || ip.dst==203.132.25.35 || ip.src==203.132.25.35 || ip.src==203.132.26.155  || ip.dst==203.132.25.36 ||ip.src==203.132.25.36`

Only tries to contact lb-agora.ubisoft.com for some reasons over TCP. This is the next thing to investigate.

### 4. Connection to servers
The first authentication step is to connect to every server and close the connection.

### 5. Authentication
The game sends 5 bytes to lb-agora.ubisoft.com and then waits for the server to send back a certificate hashed with sha256 but there seems to be extra bits as the game expect the hash to be 256 bytes while a sha256 is 32 bytes. The hash part seems to be compared to the file signature.pub in some ways.

### 20.Future
There's a HMACSha1 key with it's size inside of the bdNatTraversalClient object. It is needed to sign some of the packets.