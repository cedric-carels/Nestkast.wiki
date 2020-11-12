Het betreft de verschillende bibliotheken die gebruikt worden in de programmatie

### Raspberry Pi als een gerouteerd draadloos toegangspunt
**Toegangspunt en de netwerkbeheersoftware**
- ``hostapd``: acces point softwarepakket
- ``dnsmasq``: Netwerkbeheerdiensten aan draadloze clients
- ``netfilter-persistent`` en ``iptables-persistent``: firewallregels op te slaan en herstellen bij opstarten van Raspberry Pi

**Netwerkrouter**
- ``dhcpcd``: IP-configuratie van de draadloze interface
- ``routed-ap.conf`` schakel routering en IP-maskering in

[Meer INFO over Raspberry Pi als een gerouteerd draadloos toegangspunt](https://www.raspberrypi.org/documentation/configuration/wireless/access-point-routed.md)

### OwnCloud
Zorgt ervoor dat je kan inloggen op ownCloud
- ``apache2``
- ``PHP``

[Meer INFO over hoe inloggen via OwnCloud](http://blog.evomailserver.com/how-to-install-and-configure-owncloud-10-on-raspberry-pi/)

[Terug naar huis](https://github.com/cedric-carels/Nestkast/wiki)