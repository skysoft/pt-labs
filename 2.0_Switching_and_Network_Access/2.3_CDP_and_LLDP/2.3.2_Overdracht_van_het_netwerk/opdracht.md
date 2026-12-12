# Lab 2.3.2 - Overdracht van het netwerk

CCNA 200-301 v2.0 - leerdoel 2.3. Documentatie controleren.

Packet Tracer-bestand: [2.3.2_overdracht_van_het_netwerk.pkt](2.3.2_overdracht_van_het_netwerk.pkt)

**Leerdoel (CCNA 200-301 v2.0, 2.3):** de juistheid van netwerkdocumentatie controleren met CDP en LLDP.

## Scenario
Logistiek bedrijf De Laadklep neemt het beheer over van een ander IT-bedrijf. Bij de overdracht hoort onderstaande documentatie. Jouw opdracht: **controleer of de documentatie klopt** met behulp van CDP en LLDP, en lever een gecorrigeerde versie op.

**Er zitten 5 fouten in de documentatie.** Het netwerk zelf werkt; je hoeft niets aan de configuratie te veranderen.

**Spelregel:** in Packet Tracer zie je de kabels gewoon. Doe alsof je ze niet ziet: ga niet met de muis over een kabel en gebruik alleen wat CDP en LLDP je vertellen. De namen op het canvas zijn de **stickers** op de apparaten.

## Documentatie van het vorige IT-bedrijf

### Apparaten (beheer-VLAN 1, 10.10.0.0/24)
| Apparaat | Rol | Beheeradres |
|---|---|---|
| EDGE | internetrouter | 10.10.0.1 |
| SW-CORE | kernswitch | 10.10.0.2 |
| SW-A | switch kantoor | 10.10.0.3 |
| SW-B | switch magazijn | 10.10.0.4 |
| R-LAB | testrouter | 10.10.0.21 |
| R-VOIP | telefonie-router | 10.10.0.23 |

### Bekabeling
| # | Van | Poort | Naar | Poort |
|---|---|---|---|---|
| 1 | EDGE | Gi0/0 | SW-CORE | Fa0/1 |
| 2 | SW-CORE | Fa0/2 | SW-A | Fa0/1 |
| 3 | SW-CORE | Fa0/3 | SW-B | Fa0/1 |
| 4 | SW-CORE | Fa0/4 | R-VOIP | Gi0/0 |
| 5 | SW-CORE | Fa0/5 | R-LAB | Gi0/0 |

Op alle routers en switches staan CDP en LLDP aan.

## Toegang
- Routers en switches: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- Druk na het openen één keer op **Fast Forward Time** (onderaan), zodat CDP en LLDP hun buren kennen.

## Opdrachten
1. Controleer elke regel van beide tabellen met CDP en/of LLDP (`show cdp neighbors`, `show cdp neighbors detail`, `show cdp entry <naam>`, `show lldp neighbors`, `show lldp neighbors detail`). Werk vanaf SW-CORE en open de CLI van de andere apparaten als dat nodig is.
2. Maak een **afwijkingenlijst**:

| # | Wat staat er in de documentatie? | Wat is de werkelijkheid? | Met welk commando aangetoond? |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |
| 4 | | | |
| 5 | | | |

3. Lever een gecorrigeerde apparatentabel, bekabelingstabel en topologietekening op.

### Reflectie
1. Welke afwijking kon je **niet** met alleen `show cdp neighbors` vinden, en welk commando had je daarvoor nodig?
2. Eén van de afwijkingen kan in de praktijk problemen geven met spanning tree. Welke, en waarom? (tip: `show spanning-tree` op de switches)
3. Hoe zou je voorkomen dat documentatie weer gaat afwijken van de werkelijkheid?

Je docent bespreekt daarna je afwijkingenlijst.

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
