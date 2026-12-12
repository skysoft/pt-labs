# Lab 2.4.1 - De gereedschapskist

CCNA 200-301 v2.0 - leerdoel 2.4. Verkenningslab.

Packet Tracer-bestand: [2.4.1_de_gereedschapskist.pkt](2.4.1_de_gereedschapskist.pkt)

**Leerdoel (CCNA 200-301 v2.0, 2.4):** basisproblemen op laag 2 en 3 troubleshooten met show-commando's (inclusief logs), ping, extended ping, traceroute en packet capture.

## Scenario
Je begint als junior netwerkbeheerder bij adviesbureau De Kompasroos. Het netwerk **werkt**. Voordat je storingen gaat oplossen, leer je het gereedschap kennen op een netwerk waarvan je weet dat het goed is. Zo herken je later wat "normaal" is.

## Netwerk
```
DNS-8.8.8.8 - INTERNET - R1 (Gi0/1)
                         R1 Gi0/0 192.168.1.1 - SW1 (192.168.1.2) - PC1 .11 (Fa0/2), PC2 .12 (Fa0/3)
                         R1 Gi0/2 10.0.12.1/30 - R2 Gi0/0 10.0.12.2
                                                 R2 Gi0/1 10.0.23.1/30 - R3 Gi0/0 10.0.23.2
                                                                         R3 Gi0/1 192.168.3.1 - SRV1 192.168.3.10 (webserver, syslogserver)
```
Statische routering; R1 doet NAT naar "internet" (router INTERNET met server 8.8.8.8).

## Toegang
- Routers en switches: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- PC's en server: tabblad **Desktop** > **Command Prompt** of **Web Browser**.
- Druk na het openen één keer op **Fast Forward Time** (onderaan), zodat spanning tree klaar is.

## Opdrachten

### Deel 1 - Theorie
1. Noem de 8 syslog-severity-niveaus (0 t/m 7) met hun naam. Welk niveau hebben `%LINK-3-UPDOWN` en `%LINEPROTO-5-UPDOWN`?
2. Wat betekenen bij een IOS-ping de tekens `!`, `.`, `U` en `M`?
3. Hoe werkt traceroute? (tip: TTL)

### Deel 2 - Show-commando's
1. Voer op R2 uit en leg in één zin uit wat je ziet: `show ip interface brief`, `show interfaces GigabitEthernet0/1` (let op MTU, tellers en errors), `show ip route`, `show ip arp`, `show version | include uptime|reload`.
2. Ping vanaf PC1 naar 192.168.3.10. Bekijk daarna op SW1 `show mac address-table`. Op welke poort zit PC1? Welk MAC-adres hoort bij Fa0/1 (tip: `show interfaces GigabitEthernet0/0` op R1)?

### Deel 3 - Logs
1. Bekijk `show logging` op R2. Welke instellingen staan bovenaan (console, buffer, trap)?
2. Zet Gi0/2 van R2 uit en weer aan (`shutdown` / `no shutdown`). Welke meldingen verschijnen er, en met welk severity-niveau? Gi0/2 heeft geen kabel: wat zie je daaraan in de meldingen?
3. Welke melding verschijnt er als je de configuratie wijzigt? Waarom is die handig bij troubleshooting?
4. **Syslogserver:** stuur de logs van R2 naar SRV1: `logging 192.168.3.10`. Zet Gi0/2 nog een keer uit en aan. Open op SRV1 **Services** > **SYSLOG** en bekijk de meldingen.
   - Welk bronadres (*HostIP*) staat erbij? Waarom niet 10.0.12.2?
   - Zet nu Gi0/1 van R2 uit en weer aan. Welke meldingen komen er **niet** aan op de syslogserver, en waarom? Wat leer je hiervan over een syslogserver als enige bron bij een storing?

### Deel 4 - Ping en extended ping
1. Ping vanaf R1 naar 192.168.3.10. Welk bronadres gebruikt R1? (tip: welke interface gaat het pakket uit?)
2. Ping opnieuw met bronadres 192.168.1.1 via de **interactieve** extended ping: typ alleen `ping` en beantwoord de vragen:
   ```
   Protocol [ip]:
   Target IP address: 192.168.3.10
   Repeat count [5]: 3
   Datagram size [100]: 1450
   Timeout in seconds [2]:
   Extended commands [n]: y
   Source address or interface: 192.168.1.1
   (de rest: Enter)
   ```
   Welke regel in de uitvoer laat zien dat het bronadres is gebruikt?
3. Ping vanaf R3 naar 172.16.0.1 (een netwerk dat nergens bestaat). Wat zie je, en welke router stuurt het antwoord? (tip: volg de default routes)

### Deel 5 - Traceroute
1. Vanaf R1: `traceroute 192.168.3.10`. Vanaf PC1: `tracert 192.168.3.10` en `tracert 8.8.8.8`.
2. Waarom zie je bij hop 1 vanaf PC1 het adres 192.168.1.1, en bij hop 2 het adres 10.0.12.2?
3. Wat betekenen regels met `* * *`?

### Deel 6 - Pakketten bekijken (simulatiemodus)
In plaats van een packet capture gebruik je in Packet Tracer de **simulatiemodus** (rechtsonder **Simulation**). Zet in *Edit Filters* alleen **ARP**, **ICMP**, **TCP** en **HTTP** aan.
1. Wis op PC1 de ARP-cache: `arp -d`. Ping vanaf PC1 één keer naar 192.168.3.10 (`ping -n 1 192.168.3.10`) en druk op **Play** of **Capture/Forward**.
   - Welke twee ARP-pakketten zie je, en waarom zijn die nodig voor de ping? Naar welk IP-adres vraagt PC1?
   - Klik in de Event List op de ICMP-reply bij aankomst op PC1 (kolom *Info*). Wat is de TTL? Hoeveel routers zijn er gepasseerd, als SRV1 begint met TTL 128?
2. Open op PC1 de **Web Browser** en ga naar `http://192.168.3.10`.
   - Zoek de TCP-handshake naar poort 80 (drie pakketten). Welke flags hebben ze? (tip: klik het pakket open, tabblad *Inbound PDU Details*)
3. Zet de simulatiemodus weer uit (**Realtime**).

### Deel 7 - Reflectie
1. Welk gereedschap zou je als eerste pakken bij "de website doet het niet"?
2. Waarom is een ping met een ander bronadres soms nodig om een probleem te vinden?
3. Waarom is een syslogserver handig, en waarom moet je ook de lokale log (`show logging`) blijven bekijken?

Je docent bespreekt daarna je antwoorden.

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
