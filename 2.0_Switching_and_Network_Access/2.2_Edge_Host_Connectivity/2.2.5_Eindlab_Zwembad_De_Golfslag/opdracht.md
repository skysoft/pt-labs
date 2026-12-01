# Lab 2.2.5 - Eindlab Zwembad De Golfslag

CCNA 200-301 v2.0 - leerdoel 2.2. Eindlab (troubleshooting).

Packet Tracer-bestand: [2.2.5_eindlab_zwembad_de_golfslag.pkt](2.2.5_eindlab_zwembad_de_golfslag.pkt)

**Leerdoel (CCNA 200-301 v2.0, 2.2):** Layer 2-poortinstellingen voor eindapparaten (VLAN, port channel en LACP): desktop, printer, IoT, access points, VoIP, virtualized hosts en network appliances.

## Scenario
Zwembad De Golfslag heeft een nieuw netwerk. De installateur heeft de switches SW1 (kantoor en hal) en SW-SRV (serverruimte) ingesteld en is vertrokken. Bij de oplevering blijkt:
- "De camera bij de ingang is offline."
- "De printer op kantoor is verdwenen."
- "Gasten op het wifi van AP1 hebben geen internet; het personeel op AP1 wel."
- "AP2 maakt geen verbinding met de wireless controller."
- "De testserver (VM-TEST) is onbereikbaar; de webserver (VM-WEB) werkt wel."
- "De NAS is onbereikbaar."

**Er zitten 6 fouten in dit lab.** CORE, EDGE en INTERNET zijn correct; de fouten zitten op SW1 en SW-SRV.

## Ontwerp
| VLAN | Naam | Subnet (gateway .1 op CORE) |
|---|---|---|
| 10 | PERSONEEL | 192.168.10.0/24 |
| 20 | PRINTERS | 192.168.20.0/24 |
| 30 | IOT | 192.168.30.0/24 |
| 40 | AP-BEHEER | 192.168.40.0/24 |
| 45 | WLC | 192.168.45.0/24 |
| 50 | GASTEN | 192.168.50.0/24 |
| 60 / 61 | VM-PRODUCTIE / VM-TEST | 192.168.60.0/24 / 192.168.61.0/24 |
| 69 | HV-BEHEER | 192.168.69.0/24 |
| 70 | OPSLAG | 192.168.70.0/24 |
| 99 | BEHEER (native op uplinks) | 192.168.99.0/24 |
| 150 | VOICE | 192.168.150.0/24 (DHCP op CORE) |
| 999 | PARKEER | - |

**SW1 (3560-24PS, PoE)**
| Poort | Apparaat | Ontwerp | Adres(sen) |
|---|---|---|---|
| Gi0/1 | uplink CORE | trunk, native 99 | 192.168.99.2 (SW1) |
| Fa0/1 | IP-telefoon TEL1 + PC1 | data 10, voice 150, PortFast | TEL1 via DHCP; PC1 192.168.10.11 |
| Fa0/2 | AP1 standalone | trunk, native 40, allowed 10,40,50, geen DTP, PortFast trunk | 192.168.40.11; SSID's 192.168.10.21 (VLAN 10), 192.168.50.21 (VLAN 50) |
| Fa0/3 | AP2 lightweight | access 40, PortFast | 192.168.40.12 |
| Fa0/4 | CAM1 camera | access 30, PortFast | 192.168.30.10 |
| Fa0/5 | PRN1 printer | access 20, PortFast | 192.168.20.10 |
| Fa0/6 - 24, Gi0/2 | ongebruikt | VLAN 999, shutdown | - |

**SW-SRV (2960)**
| Poort | Apparaat | Ontwerp | Adres(sen) |
|---|---|---|---|
| Gi0/1 | uplink CORE | trunk, native 99 | 192.168.99.3 (SW-SRV) |
| Fa0/1 | HV1 hypervisor | trunk, native 69, allowed 60,61,69, geen DTP, PortFast trunk | 192.168.69.10; VM-WEB 192.168.60.11; VM-TEST 192.168.61.11 |
| Fa0/2 - Fa0/3 | NAS1 | Port-channel 2, LACP active, access 70, PortFast | 192.168.70.10 |

WLC1 (192.168.45.10) hangt aan CORE. EDGE verbindt het netwerk met "internet" (router INTERNET met een server op **8.8.8.8**), met NAT.

**Let op - nabootsing in Packet Tracer (zoals in de labs 2.2.2 en 2.2.3):**
- TEL1 is een echte IP-telefoon (7960) met PoE van SW1; PC1 zit op de PC-poort van de telefoon.
- **AP1** en **HV1** zijn routers: Gi0/0 is het ongetagde (beheer)adres, de subinterfaces zijn de SSID's (AP1: Gi0/0.10 en Gi0/0.50) of de VM's (HV1: Gi0/0.60 en Gi0/0.61).
- **NAS1** is een switch met een LACP-bundel en een beheeradres als NAS-adres. **Pas NAS1 niet aan**; show-commando's mag je wel gebruiken.
- AP2, CAM1 en PRN1 zijn pc's; WLC1 is een server.

## Toegang
- Routers, switches, AP1, HV1 en NAS1: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- Pc's: **Desktop → Command Prompt**.
- Na een wijziging duurt het even voordat spanning tree een poort doorlaat. Met **Fast Forward Time** (onderaan) gaat dat sneller. De eerste ping na een wijziging kan mislukken door ARP; ping dan nog een keer.

## Testen
- Vanaf PC1, CAM1, PRN1, AP2: `ping <adres>`.
- AP1 (CLI): `ping 192.168.10.1` (SSID Personeel), `ping 192.168.50.1` (SSID Gasten), `ping 192.168.40.1` (beheer).
- Internet vanaf een SSID van AP1: gebruik een **extended ping**. Typ `ping` zonder adres en druk op Enter bij elke vraag, behalve:
  - *Target IP address*: `8.8.8.8`
  - *Extended commands [n]*: `y`
  - *Source address or interface*: `192.168.50.21` (Gasten) of `192.168.10.21` (Personeel)
- HV1 (CLI) is te pingen op alle drie de adressen; de VM's test je vanaf PC1.

## Opdrachten
1. Test alle meldingen en noteer de symptomen.
2. Zoek en herstel de 6 fouten. Houd een **foutenlog** bij:

| # | Switch/poort | Symptoom | Oorzaak | Oplossing (commando's) | Hoe geverifieerd |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |
| 6 | | | | | |

3. Oplevering: toon aan dat elk apparaat (en elk SSID en elke VM) zijn gateway en 8.8.8.8 bereikt, AP2 de WLC bereikt, en dat `show interfaces status`, `show interfaces trunk` en `show etherchannel summary` kloppen met het ontwerp.

### Reflectie
1. Welke fout liet de switch er "goed" uitzien terwijl het niet werkte?
2. Welke show-commando's gebruik je als eerste bij een klacht over één eindapparaat, en waarom?
3. Maak een checklist (5 tot 8 punten) voor het opleveren van eindapparaat-poorten.

Je docent bespreekt daarna je foutenlog.

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
