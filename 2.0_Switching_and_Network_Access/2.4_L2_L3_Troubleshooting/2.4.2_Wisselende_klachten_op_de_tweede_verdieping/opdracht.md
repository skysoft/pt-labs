# Lab 2.4.2 - Wisselende klachten op de tweede verdieping

CCNA 200-301 v2.0 - leerdoel 2.4. Troubleshootlab.

Packet Tracer-bestand: [2.4.2_wisselende_klachten_op_de_tweede_verdieping.pkt](2.4.2_wisselende_klachten_op_de_tweede_verdieping.pkt)

**Leerdoel (CCNA 200-301 v2.0, 2.4):** basisproblemen op laag 2 en 3 troubleshooten met show-commando's (inclusief logs), ping, extended ping, traceroute en packet capture.

## Scenario
Bij notariskantoor De Zegelring komen de klachten door elkaar binnen:
- "PC1 heeft sinds vanochtend helemaal geen netwerk."
- "PC2 kan de printer en het internet niet bereiken."
- "PC3 kan niet printen."
- "De printer (192.168.20.20) is voor niemand bereikbaar."
- "De beheerder kan SW2 niet meer bereiken op 192.168.99.3."

**Er zitten 4 fouten in dit lab.** Werk methodisch: kijk **eerst in de logs en show-commando's** voordat je iets verandert, en schrijf bij elke fout op met welk commando, welke logmelding of welke instelling je hem vond.

## Ontwerp
| VLAN | Naam | Subnet | Gateway (R1, router-on-a-stick) |
|---|---|---|---|
| 10 | KANTOOR | 192.168.10.0/24 | 192.168.10.1 |
| 20 | SECRETARIAAT | 192.168.20.0/24 | 192.168.20.1 |
| 99 | BEHEER (native) | 192.168.99.0/24 | 192.168.99.1 |

| Apparaat | Aangesloten op | VLAN | Adres |
|---|---|---|---|
| PC1 | SW2 Fa0/2 | 10 | 192.168.10.11 |
| PC2 | SW2 Fa0/3 | 10 | 192.168.10.12 |
| PC3 | SW1 Fa0/3 | 20 | 192.168.20.11 |
| PRN1 (printer) | SW1 Fa0/4 | 20 | 192.168.20.20 |
| SW1 / SW2 | Vlan99 | 99 | 192.168.99.2 / .3 |

Verbindingen: R1 Gi0/0 - SW1 Fa0/1 (trunk), SW1 Fa0/2 - SW2 Fa0/1 (trunk). Alle trunks: native VLAN 99. R1 doet NAT naar "internet" (router INTERNET met server 8.8.8.8; test: 8.8.8.8).

## Toegang
- Routers en switches: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- PC's: **Desktop** > **Command Prompt** of **IP Configuration**.
- Printer: **Config** > **FastEthernet0** (adres en masker) en **Config** > **Settings** (gateway). De printer kan zelf niet pingen; test hem vanaf een ander apparaat.
- Druk na het openen één keer op **Fast Forward Time** (onderaan), zodat spanning tree klaar is.

## Handige commando's
`show logging`, `show ip interface brief`, `show interfaces status`, `show mac address-table`, `show ip arp`, `show interfaces trunk`, `show vlan brief`; op de pc's: `ipconfig`, `arp -a` (ARP-tabel), `arp -d` (ARP-tabel legen)

## Opdrachten
1. Verzamel eerst informatie: bekijk op **elk** netwerkapparaat `show logging`. Noteer elke opvallende melding.
2. Zoek en herstel de 4 fouten. Houd een **foutenlog** bij:

| # | Apparaat | Symptoom | Gevonden met (commando/logmelding/instelling) | Oorzaak | Oplossing | Hoe geverifieerd |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |

3. Toon aan het eind aan dat PC1, PC2 en PC3 elkaar, de printer, SW2 (192.168.99.3) en 8.8.8.8 bereiken.

### Reflectie
1. Welke fout(en) vond je dankzij de logs, en welke met show-commando's of door een instelling te bekijken?
2. Een van de fouten is een **dubbel IP-adres**. Bekijk op PC3 `arp -a`: bij welk MAC-adres hoort 192.168.20.1, en van welk apparaat is dat MAC (tip: `show interfaces GigabitEthernet0/0` op R1, `show mac address-table` op SW1)?
   In een echt netwerk meldt R1 zo'n conflict met `%IP-4-DUPADDR: Duplicate address 192.168.20.1 on ..., sourced by <MAC>`. Leg uit hoe je met dat MAC-adres en de MAC-tabel de poort van de "dader" vindt. Waarom kan een printer met het gatewayadres er ook voor zorgen dat **andere** apparaten in VLAN 20 geen internet meer hebben? (tip: ARP)

Je docent bespreekt daarna je foutenlog.

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
