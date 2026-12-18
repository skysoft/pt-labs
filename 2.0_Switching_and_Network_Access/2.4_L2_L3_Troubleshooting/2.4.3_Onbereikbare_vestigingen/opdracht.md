# Lab 2.4.3 - Onbereikbare vestigingen

CCNA 200-301 v2.0 - leerdoel 2.4. Troubleshootlab.

Packet Tracer-bestand: [2.4.3_onbereikbare_vestigingen.pkt](2.4.3_onbereikbare_vestigingen.pkt)

**Leerdoel (CCNA 200-301 v2.0, 2.4):** basisproblemen op laag 2 en 3 troubleshooten met show-commando's, ping, extended ping, traceroute en packet capture.

## Scenario
Groothandel De Vrachtwagen heeft een hoofdkantoor (R1) en twee vestigingen: A (R3) en B (R4), verbonden via R2. Meldingen:
- "PC1 kan SRV-A (192.168.3.10) niet bereiken. Vreemd: vanaf R1 zelf lukt een ping naar SRV-A wel."
- "SRV-B (192.168.4.10) is onbereikbaar."
- "De printer van vestiging B (192.168.5.10) is onbereikbaar."
- "De back-upsoftware op PC1 zet elke nacht bestanden via **FTP** op SRV-B en krijgt een time-out. Naar SRV-A lukt de back-up wel." (Deze melding kun je pas goed testen als SRV-B weer te pingen is.)

**Er zitten 4 fouten in dit lab.** Gebruik vooral **ping, extended ping (met een ander bronadres) en traceroute** om de plek van elk probleem te vinden, voordat je in de configuratie duikt.

## Ontwerp
```
PC1 192.168.1.11 - G0/0 R1 G0/2 --10.0.12.0/30-- G0/0 R2 G0/1 --10.0.23.0/30-- G0/0 R3 G0/1 - SRV-A 192.168.3.10
                   R1 G0/1 = internet                  R2 G0/2 --10.0.24.0/30-- G0/0 R4 G0/1 - SRV-B 192.168.4.10
                                                                                   R4 G0/2 - PRN-B 192.168.5.10
```
| Router | Interfaces |
|---|---|
| R1 | G0/0 192.168.1.1/24, G0/2 10.0.12.1/30, G0/1 203.0.113.2/30 (internet, NAT) |
| R2 | G0/0 10.0.12.2, G0/1 10.0.23.1, G0/2 10.0.24.1 (alle /30) |
| R3 | G0/0 10.0.23.2/30, G0/1 192.168.3.1/24 |
| R4 | G0/0 10.0.24.2/30, G0/1 192.168.4.1/24, G0/2 192.168.5.1/24 |

- **Routering (statisch):** R1 heeft een route naar elk vestigings-LAN via R2 en een default route naar internet (203.0.113.1). R2 heeft routes naar de LAN's van R3 en R4 en een default route naar R1. R3 en R4 hebben een default route naar R2.
- **Beleid:** er staan **geen** ACL's op de verbindingen tussen de vestigingen.
- Hosts gebruiken als gateway het .1-adres van hun LAN. Internet test je met 8.8.8.8.

## Toegang
- Routers: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- PC1: **Desktop** > **Command Prompt**. SRV-A en SRV-B zijn FTP-servers (gebruiker **cisco** / wachtwoord **cisco**).
- Druk na het openen één keer op **Fast Forward Time** (onderaan).

## Handig
- IOS: `ping <adres>`, `traceroute <adres>`. **Extended ping** met een ander bronadres: typ alleen `ping` en beantwoord de vragen (Target IP address, ..., *Extended commands [n]:* `y`, *Source address or interface:* bijvoorbeeld `GigabitEthernet0/0`). Stoppen: Ctrl-Shift-6.
  (In Packet Tracer werkt `ping <adres> source <interface>` op één regel niet.)
- PC1: `ping <adres>`, `tracert <adres>`, `ftp <adres>` (afsluiten met `quit`)
- De eerste ping naar een nieuw adres verliest vaak 1-2 pakketten door ARP. Herhaal de ping voordat je conclusies trekt.

## Opdrachten
1. Test elke melding met ping en traceroute, vanaf PC1 én vanaf de routers (met verschillende bronadressen). Noteer bij elke melding **tot welke hop** het verkeer komt.
2. Zoek en herstel de 4 fouten. Houd een **foutenlog** bij:

| # | Apparaat | Symptoom | Gevonden met (ping/traceroute + uitvoer) | Oorzaak | Oplossing | Hoe geverifieerd |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |

3. Toon aan het eind aan dat PC1 SRV-A, SRV-B, PRN-B en 8.8.8.8 bereikt, en dat een FTP-login op SRV-B lukt.

### Reflectie
1. Waarom lukte de ping van R1 naar SRV-A wel, en die van PC1 niet?
2. Hoe herken je een routinglus in de uitvoer van traceroute?
3. Waar ging het verkeer naar de printer van vestiging B naartoe vóór het herstel? Hoe zag je dat?
4. Bij de back-upmelding werkte ping naar SRV-B wél. Wat zegt dat over de plek (laag) van het probleem, en hoe heb je de oorzaak gevonden?

Je docent bespreekt daarna je foutenlog.

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
