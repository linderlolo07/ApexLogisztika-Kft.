A cég bemutatása
Csapatnév: 3Bitesek
Csapattagok: Linder Lóránt (PM), Kovács Dávid, Vasas Roland
Apexlogisztika Kft. – Professzionális informatikai és hálózati szolgáltatások
Az Apexlogisztika Kft. bemutatása
Az Apexlogisztika Kft. egy informatikai szolgáltatásokat nyújtó vállalat, amely vállalkozások és intézmények számára korszerű számítógépes hálózatok tervezésével, kiépítésével, konfigurálásával és üzemeltetésével foglalkozik.
A vállalat fő célja, hogy ügyfelei számára olyan stabil, biztonságos és jól strukturált informatikai infrastruktúrát biztosítson, amely lehetővé teszi a munkavállalók hatékony együttműködését, az adatok biztonságos továbbítását és a vállalati erőforrások megfelelő elérését.
Az Apexlogisztika Kft. informatikai hálózata több részlegből áll, amelyek külön VLAN-ok segítségével kerülnek elkülönítésre. A hálózati forgalom irányítását Cisco routerek és switchek végzik.
A vállalat telephelyei:
Budapest – Központ
Pécs – Fejlesztési iroda
Győr – Üzemeltetési iroda
Szeged – Ügyfélszolgálat
A telephelyek között WAN-kapcsolat biztosítja a kommunikációt.

Budapest – Központ
Helyiségek
Informatikai iroda
Fejlesztési részleg
Rendszergazdai iroda
Ügyvezetői iroda
Szerverterem
Eszközök
1 db Cisco 2911 Router
3 db Cisco 2960 Switch
3 db Access Point
2 db Server-PT
10 db PC
A budapesti központ a vállalat legfontosabb informatikai telephelye. Itt található a központi szerverinfrastruktúra és a hálózat fő routere.
A hálózatot több VLAN-ra osztjuk:
VLAN 10 – Vezetőség
VLAN 20 – Fejlesztők
VLAN 30 – Rendszergazdák
VLAN 40 – Szerverek
VLAN 50 – Vendég hálózat
A VLAN-ok lehetővé teszik, hogy az egyes részlegek hálózati forgalma elkülönüljön.
A VLAN-ok közötti kommunikációt Router-on-a-Stick megoldással biztosítjuk.

Pécs – Fejlesztési iroda
Helyiségek
Programozói iroda
Tesztelői iroda
Tárgyaló
Eszközök
1 db Cisco 2911 Router
2 db Cisco 2960 Switch
2 db Access Point
13 db PC
A pécsi iroda a vállalat szoftverfejlesztési feladatait látja el.
A fejlesztői számítógépek külön VLAN-ban működnek, így a fejlesztési hálózat elkülönül a vendéghálózattól.
A számítógépek IP-konfigurációját DHCP segítségével automatikusan biztosítjuk.

Győr – Rendszerüzemeltetési iroda
Helyiségek
Rendszergazdai iroda
Technikai iroda
Tárgyaló
Eszközök
1 db Cisco 2911 Router
2 db Cisco 2960 Switch
2 db Access Point
18 db PC
A győri telephely feladata a vállalat informatikai rendszereinek üzemeltetése és felügyelete.
A hálózat biztonságának növelésére ACL (Access Control List) szabályokat alkalmazunk.
Az ACL-ekkel meghatározható, hogy mely hálózatok kommunikálhatnak egymással.
Például a vendéghálózat nem érheti el a vállalat belső szervereit, míg a rendszergazdai VLAN teljes hozzáférést kaphat a hálózati eszközökhöz.

Szeged – Ügyfélszolgálat
Helyiségek
Ügyfélszolgálati iroda
Iroda
Tárgyaló
Eszközök
1 db Cisco 2911 Router
2 db Cisco 2960 Switch
2 db Access Point
15 db PC
A szegedi telephely a vállalat ügyfélszolgálati feladatait látja el.
A hálózatot VLAN-ok segítségével szegmentáljuk, a telephely pedig WAN-kapcsolaton keresztül kommunikál a budapesti központtal.

VLAN
A vállalat hálózatában a VLAN technológiát alkalmazzuk a hálózat logikai felosztására.
A VLAN segítségével egy fizikai switchen belül több, egymástól elkülönített hálózat hozható létre.
Ez növeli a hálózat biztonságát és megkönnyíti annak kezelését.
A switchek között Trunk kapcsolatot használunk, amely lehetővé teszi több VLAN forgalmának továbbítását ugyanazon a fizikai kapcsolaton.

DHCP
A hálózatban DHCP szolgáltatást használunk.
A DHCP automatikusan biztosítja a kliensek számára:
IP-címet
alhálózati maszkot
alapértelmezett átjárót
DNS-szerver címét
Ennek köszönhetően a hálózati eszközök konfigurálása gyorsabb és egyszerűbb.

DNS
A vállalat központi szerverén DNS-szolgáltatást alakítunk ki.
A DNS (Domain Name System) a domainneveket IP-címekhez rendeli.
Például:
server.apexlogisztika.local → 192.168.40.10
A DNS segítségével a felhasználók név alapján is elérhetik a vállalati szervereket.

OSPF
A telephelyek közötti dinamikus útválasztást OSPF (Open Shortest Path First) protokoll segítségével valósítjuk meg.
Az OSPF lehetővé teszi, hogy a routerek automatikusan megismerjék a hálózatban található útvonalakat.
Amennyiben egy hálózati kapcsolat meghibásodik, az OSPF képes új útvonalat választani.
Ez különösen fontos egy több telephelyből álló informatikai vállalat esetében.

ACL – Hálózati biztonság
A vállalat hálózatának védelme érdekében ACL szabályokat használunk.
Az ACL segítségével szabályozható a hálózati forgalom.
Például:
A vendég VLAN nem férhet hozzá a belső szerverekhez.
A fejlesztők hozzáférhetnek a fejlesztési szerverhez.
A rendszergazdák hozzáférhetnek a hálózati eszközökhöz.
A pénzügyi vagy vezetői hálózat csak a szükséges szolgáltatásokat érheti el.

NAT
Az internetkapcsolat biztosítására NAT (Network Address Translation) technológiát alkalmazunk.
A belső számítógépek privát IPv4-címeket használnak, amelyek az internet felé a routeren keresztül kerülnek lefordításra.
A NAT segítségével több belső eszköz is használhatja ugyanazt a külső IP-címet.

IPv4 címzés
A vállalat belső hálózatában privát IPv4-címeket alkalmazunk.
A VLAN-ok külön alhálózatokat kapnak:
VLAN 10: 192.168.10.0/24
VLAN 20: 192.168.20.0/24
VLAN 30: 192.168.30.0/24
VLAN 40: 192.168.40.0/24
VLAN 50: 192.168.50.0/24
A megfelelő IP-címzés biztosítja a hálózat átláthatóságát és későbbi bővíthetőségét.

A hálózat célja
Az Apexlogisztika Kft. informatikai hálózatának kialakításakor a fő szempont a biztonságos, stabil és könnyen bővíthető vállalati infrastruktúra létrehozása.
A hálózat Cisco eszközökből épül fel, és a projekt során alkalmazott technológiák:
Cisco Router
Cisco Switch
VLAN
Trunk
Router-on-a-Stick
DHCP
DNS
OSPF
ACL
NAT
WAN
IPv4
Wi-Fi
, 
  amely a csomagolóanyagok gyártásáért és az egyedi logisztikai megrendelések 
  összeszereléséért felel. Saját helyi alhálózattal és redundáns VPN 
  kapcsolattal rendelkezik a Budapest felé.
