# Lab 2.3.3 - Gaten in de netwerkkaart

CCNA 200-301 v2.0 - leerdoel 2.3. Troubleshootlab.

Packet Tracer-bestand: [2.3.3_gaten_in_de_netwerkkaart.pkt](2.3.3_gaten_in_de_netwerkkaart.pkt)

**Leerdoel (CCNA 200-301 v2.0, 2.3):** de juistheid van netwerkdocumentatie controleren met CDP en LLDP.

## Scenario
Drukkerij De Letterbak gebruikt een monitoringtool die elke nacht met CDP en LLDP een netwerkkaart tekent. Sinds een onderhoudsronde klopt die kaart niet meer: er ontbreken apparaten en verbindingen. Daarnaast meldt de beheerder:
- "SW2 is niet meer te beheren via 10.20.99.3."

**Er zitten 4 fouten in dit lab.**

## Beleid
- **CDP** staat aan op alle Cisco-apparaten en op alle interne links.
- **LLDP** staat aan op alle apparaten (behalve INTERNET: dat is de provider).
- Op de link van EDGE naar de provider (EDGE Gi0/1) staan CDP en LLDP **uit**.
- **SW-LEV** is een switch van een ander merk (nagebootst): die spreekt alleen LLDP, geen CDP.
- Beheer-VLAN 99: 10.20.99.0/24. De trunk SW1-SW2 heeft native VLAN 99.

## Documentatie (klopt wel)
| Apparaat | Beheeradres |
|---|---|
| EDGE | 10.20.99.1 |
| SW1 | 10.20.99.2 |
| SW2 | 10.20.99.3 |
| R2 | 10.20.99.4 |
| SW-LEV | 10.20.99.5 |

| Van | Poort | Naar | Poort | Soort |
|---|---|---|---|---|
| EDGE | Gi0/0 | SW1 | Fa0/1 | access VLAN 99 |
| SW1 | Fa0/2 | SW2 | Fa0/1 | trunk (native 99) |
| SW1 | Fa0/3 | R2 | Gi0/0 | access VLAN 99 |
| SW1 | Fa0/4 | SW-LEV | Fa0/1 | access VLAN 99 |
| EDGE | Gi0/1 | provider (router INTERNET) | Gi0/1 | - |

## Toegang
- Routers en switches: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- CDP en LLDP sturen hun berichten om de 60 en 30 seconden. Druk na het openen en na elke wijziging op **Fast Forward Time** (onderaan).

## Handige commando's
`show cdp`, `show cdp neighbors [detail]`, `show cdp entry <naam>`, `show cdp interface`, `show lldp`, `show lldp neighbors [detail]`, `show logging`, `show interfaces trunk`, `show running-config`

(In Packet Tracer bestaat `show lldp interface` niet; kijk dan in `show running-config`.)

## Opdrachten
1. Vergelijk op elk apparaat `show cdp neighbors` en `show lldp neighbors` met de documentatie en het beleid. Noteer wat er ontbreekt.
2. Zoek en herstel de 4 fouten. Houd een **foutenlog** bij:

| # | Apparaat | Symptoom | Oorzaak | Oplossing (commando's) | Hoe geverifieerd |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |

3. Toon aan het eind aan dat elk apparaat de juiste buren ziet (CDP en/of LLDP, volgens het beleid) en dat SW2 bereikbaar is.

### Reflectie
1. Welke fout werd pas (duidelijk) zichtbaar nadat je een andere fout had opgelost, en waarom?
2. Waarom zie je SW-LEV wel in LLDP maar nooit in CDP?

Je docent bespreekt daarna je foutenlog.

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
