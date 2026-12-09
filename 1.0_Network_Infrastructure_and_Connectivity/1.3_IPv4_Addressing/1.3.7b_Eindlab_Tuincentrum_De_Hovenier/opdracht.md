# Lab 1.3.7b - Eindlab Tuincentrum De Hovenier

CCNA 200-301 v2.0 - leerdoel 1.3. Integraal eindlab (variant B van lab 1.3.7): laat het netwerk exact overeenkomen met het ontwerpdocument.

Packet Tracer-bestand: [1.3.7b_eindlab_tuincentrum_de_hovenier.pkt](1.3.7b_eindlab_tuincentrum_de_hovenier.pkt)

**Leerdoel (CCNA 200-301 v2.0, 1.3):** IPv4-adresconfiguratie, -toewijzing en subnetting troubleshooten. Dit is een integraal eindlab van leerdoel 1.3.

## Scenario
*Tuincentrum De Hovenier* heeft een hoofdvestiging (HQ) en een filiaal (BR). Een externe partij heeft het netwerk omgezet naar een nieuw adresplan in 172.16.0.0/16, maar heeft het werk niet goed afgerond. Het **ontwerpdocument** hieronder klopt; het netwerk wijkt er op meerdere plaatsen van af.

Je opdracht: **laat het netwerk exact overeenkomen met het ontwerp**, zodat alle eindapparaten elkaar en het internet kunnen bereiken.

Er zitten **7 fouten** in het netwerk.

## Ontwerpdocument (klopt)

### Hoofdvestiging (HQ)
| Netwerk | VLAN | Subnet | Gateway | Opmerking |
|---|---|---|---|---|
| STAFF | 10 | 172.16.0.0/23 | R-HQ G0/0.10 - 172.16.0.1 | DHCP, uitgesloten 172.16.0.1 - 172.16.1.9 |
| SERVERS | 20 | 172.16.2.0/28 | R-HQ G0/0.20 - 172.16.2.1 | statisch |

### Filiaal (BR)
| Netwerk | Subnet | Gateway | Opmerking |
|---|---|---|---|
| BRANCH-LAN | 172.16.4.0/26 | R-BR G0/0 - 172.16.4.1 | DHCP via relay naar R-HQ, uitgesloten .1 - .19 en .50 |

### Verbindingen
| Link | Subnet | Adressen |
|---|---|---|
| WAN HQ-BR | 172.16.255.8/30 | R-HQ G0/1 .9 - R-BR G0/1 .10 |
| Provider | 203.0.113.16/29 (publiek, van ISP) | ISP G0/1 .17 - R-HQ G0/2 .18 (PAT) |

Achter de ISP-router staat de server **INTERNET** met het adres **8.8.8.8**: gebruik dat als testadres.

### Eindapparaten
| Apparaat | Locatie | IP-adres | Gateway |
|---|---|---|---|
| HQ-PC1 | VLAN 10 (SW-HQ Fa0/1) | DHCP | via DHCP |
| HQ-SRV | VLAN 20 (SW-HQ Fa0/2) | 172.16.2.10/28 | 172.16.2.1 |
| BR-PC1 | filiaal (SW-BR Fa0/1) | DHCP | via DHCP |
| BR-PRN (printer) | filiaal (SW-BR Fa0/2) | 172.16.4.50/26 | 172.16.4.1 |
| INET-PC | klant van de provider | 198.51.100.10/24 | 198.51.100.1 |

### Routing en NAT
- R-HQ: default route naar de ISP (203.0.113.17) en een statische route naar het **hele** filiaal-LAN via R-BR.
- R-BR: default route naar R-HQ; DHCP-relay (`ip helper-address`) naar 172.16.255.9.
- R-HQ doet PAT (overload) op G0/2 voor **alle** interne adressen in 172.16.0.0/16.
- R-HQ is de DHCP-server voor STAFF en BRANCH-LAN.

De router ISP en de server INTERNET zijn van de provider. Je mag ze bekijken, maar niet aanpassen.

## Toegang
- Routers en switches: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- PC's en server: klik op het apparaat en open **Desktop → Command Prompt** of **Desktop → IP Configuration**.
- De printer BR-PRN heeft geen Command Prompt. Je stelt hem in via het tabblad **Config → FastEthernet0** (adres en masker) en **Config → Settings** (gateway). Test hem door hem vanaf een ander apparaat te pingen.
- Een DHCP-client vraagt een nieuw adres aan met `ipconfig /renew`. Krijg je `DHCP request failed`, probeer het dan nog een keer: de eerste aanvraag na een herstel kan mislukken.

## Opdrachten

### Deel 1 - Subnetting vooraf
Beantwoord eerst, zonder het netwerk te bekijken:
1. Wat zijn het eerste en het laatste bruikbare adres en het broadcastadres van 172.16.0.0/23? Is 172.16.1.0 een geldig hostadres?
2. Hoeveel hosts passen er in 172.16.2.0/28, en wat is het laatste bruikbare adres?
3. Welke /30-subnetten liggen direct voor en na 172.16.255.8/30?
4. Geef de wildcardmasker die precies 172.16.0.0/16 dekt, en die precies 172.16.0.0/22 dekt.

### Deel 2 - Plan van aanpak
Kies een methode (bottom-up, top-down, divide-and-conquer of follow-the-path) en leg in 3-5 zinnen uit waarom.

### Deel 3 - Baseline
Maak een pingmatrix tussen HQ-PC1, HQ-SRV, BR-PC1, BR-PRN en INET-PC, naar alle gateways en naar 8.8.8.8. Noteer OK of FAIL.

### Deel 4 - Documentatie vergelijken
Verzamel van elk apparaat de werkelijke IPv4-configuratie en zet die naast het ontwerpdocument. Markeer elke afwijking. Let op **elk** getal: adres, masker, wildcard, pool, route.

Handige commando's:
- IOS: `show ip interface brief`, `show ip interface`, `show running-config`, `show ip route`, `show ip dhcp binding`, `show ip dhcp pool`, `show ip nat translations`, `show ip nat statistics`, `show access-lists`
- PC: `ipconfig`, `ipconfig /all`, `arp -a`, `tracert`

### Deel 5 - Fouten herstellen (foutenlog)
Houd een foutenlog bij:

| # | Apparaat | Symptoom | Gevonden met | Oorzaak | Herstel | Getest? |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |
| 7 | | | | | | |

Test na **elke** wijziging opnieuw.

### Deel 6 - Eindverificatie
- Alle eindapparaten kunnen elkaar pingen.
- HQ-PC1, HQ-SRV en BR-PC1 kunnen 8.8.8.8 en INET-PC (198.51.100.10) pingen.
- HQ-PC1 en BR-PC1 hebben een lease uit het juiste bereik.
- De hele configuratie komt overeen met het ontwerpdocument.

### Deel 7 - Reflectie
1. Bij welke fout was het symptoom het verst verwijderd van de oorzaak?
2. Welke fouten verborgen een andere fout? Geef een voorbeeld.
3. Welke fout werkte "half" (voor een deel van de apparaten wel, voor een ander deel niet)? Hoe kwam dat?
4. Welke drie maatregelen zou je nemen om dit soort fouten bij een adresmigratie te voorkomen?

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
