# Lab 2.4.5 - Eindlab Autobedrijf De Versnelling

CCNA 200-301 v2.0 - leerdoel 2.4. Troubleshootlab (eindlab).

Packet Tracer-bestand: [2.4.5_eindlab_autobedrijf_de_versnelling.pkt](2.4.5_eindlab_autobedrijf_de_versnelling.pkt)

**Leerdoel (CCNA 200-301 v2.0, 2.4):** basisproblemen op laag 2 en 3 troubleshooten met show-commando's (inclusief logs), ping, extended ping, traceroute en packet capture (in Packet Tracer: de simulatiemodus).

## Scenario
Autobedrijf De Versnelling heeft een kantoor (VLAN 10) en een werkplaats (VLAN 20) op R1, en een serverruimte achter R2 met het dealer-managementsysteem **DMS**. Na een onderhoudsweekend zijn er vijf klachten:
- "De beheerder kan SW2 niet bereiken (192.168.99.3)."
- "PC2 in de werkplaats heeft geen netwerk."
- "Niemand bereikt het DMS (192.168.30.200)."
- "De switches kunnen hun configuratie-back-up niet naar het DMS sturen (verkeer vanuit het beheer-VLAN 99)."
- "De DMS-webinterface (http://192.168.30.200) opent niet."

**Er zitten 6 fouten in dit lab.** Voor elke fout is een ander gereedschap het handigst. Vermeld in je foutenlog steeds **welk gereedschap** de fout aantoonde.

## Ontwerp
```
DNS-8.8.8.8 ── INTERNET ── G0/2 R1 G0/1 10.0.12.1/30 ─── G0/0 R2 10.0.12.2/30
                               │ G0/0 trunk                R2 G0/1 192.168.30.1/24 ── SRV-DMS 192.168.30.200
                               │ (.10 192.168.10.1, .20 192.168.20.1, .99 native 192.168.99.1)
                              Fa0/1 SW1 ── Fa0/2 PC1 (VLAN 10)
                                    SW1 Fa0/3 ── Fa0/1 SW2 (trunk, native 99)
                                                 SW2 Fa0/2 PC2 (VLAN 20), Fa0/3 PC3 (VLAN 20)
```
| Apparaat | Adres | VLAN | Gateway |
|---|---|---|---|
| PC1 | 192.168.10.11/24 | 10 | 192.168.10.1 |
| PC2 | 192.168.20.11/24 | 20 | 192.168.20.1 |
| PC3 | 192.168.20.12/24 | 20 | 192.168.20.1 |
| SW1 / SW2 (Vlan99) | 192.168.99.2 / .3 | 99 | 192.168.99.1 |
| SRV-DMS (web op poort 80) | 192.168.30.200/24 | - | 192.168.30.1 |

- **R1:** route naar 192.168.30.0/24 via R2, default route naar internet (NAT).
- **R2:** routes naar de LAN's 192.168.10.0/24, 192.168.20.0/24 en 192.168.99.0/24 via R1. **Geen** default route (het DMS mag niet het internet op). Alle drie de LAN's (ook beheer) moeten het DMS kunnen bereiken.
- Alle trunks: native VLAN 99. Internet test je met 8.8.8.8.

## Toegang
- Routers en switches: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- PC's: **Desktop** > **Command Prompt**, **IP Configuration** of **Web Browser**.
- Server: tabblad **Services** (en **Desktop** > **IP Configuration**).
- Druk na het openen één keer op **Fast Forward Time** (onderaan).

## Gereedschap in Packet Tracer
- **Logs:** `show logging` op een router of switch.
- **Extended ping:** typ op een router alleen `ping` (zonder adres) en beantwoord de vragen. Bij *Extended commands [n]* typ je `y`; bij *Source address or interface* geef je bijvoorbeeld `GigabitEthernet0/0.20` op. (De korte vorm `ping X source Y` werkt in Packet Tracer niet.)
- **Traceroute:** `traceroute` op een router of `tracert` op een pc.
- **Packet capture = simulatiemodus:** klik rechtsonder op **Simulation**, zet via **Edit Filters** alleen de protocollen aan die je nodig hebt (bijvoorbeeld ICMP, TCP, HTTP), start de test en druk op **Play** of **Capture/Forward**. Klik op een pakket in de Event List om de inhoud per OSI-laag te zien. Terug met **Realtime**.

## Opdrachten
1. Reproduceer elke klacht en kies bewust je gereedschap: `show logging`, show-commando's, ping/extended ping (met `source`), traceroute, of de simulatiemodus.
2. Zoek en herstel de 6 fouten. Houd een **foutenlog** bij:

| # | Apparaat | Symptoom | Gereedschap + wat je zag | Oorzaak | Oplossing | Hoe geverifieerd |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |
| 5 | | | | | | |
| 6 | | | | | | |

3. Oplevering: alle pc's bereiken elkaar, 8.8.8.8 en het DMS; R1 bereikt het DMS met een extended ping vanaf **elk** van zijn drie LAN-subinterfaces (.10, .20 en .99); de webinterface van het DMS werkt; beide switches zijn beheerbaar en kunnen het DMS pingen.

### Reflectie
1. Welke fout verborg een andere fout?
2. Welk gereedschap zou je voortaan als eerste gebruiken bij (a) "één pc doet het niet", (b) "een hele vestiging is onbereikbaar", (c) "een applicatie werkt niet maar ping wel"?
3. Een extended ping geeft bij de ene bron `.....` en bij de andere `UUUUU`. Wat is het verschil in betekenis?

Je docent bespreekt daarna je foutenlog.

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
