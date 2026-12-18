# Lab 2.4.4 - Wat gaat er over de lijn?

CCNA 200-301 v2.0 - leerdoel 2.4. Troubleshootlab.

Packet Tracer-bestand: [2.4.4_wat_gaat_er_over_de_lijn.pkt](2.4.4_wat_gaat_er_over_de_lijn.pkt)

**Leerdoel (CCNA 200-301 v2.0, 2.4):** basisproblemen troubleshooten met show-commando's, ping, traceroute en **packet capture output**.

## Scenario
Bij opleidingsinstituut De Leergang zijn er vier klachten. De show-commando's op de routers zien er op het eerste gezicht goed uit. Jouw collega zegt: "Kijk gewoon wat er over de lijn gaat."
- "PC2 kan niets buiten zijn eigen subnet bereiken; PC1 naast hem wel."
- "PC3 krijgt geen IP-adres."
- "Het intranet op SRV1 (http://192.168.50.10) werkt niet, maar SRV1 reageert wel op ping."
- "De archiefserver SRV2 (192.168.30.10) is onbereikbaar."

**Er zitten 4 fouten in dit lab.** Bekijk voor elke klacht de pakketten in de **simulatiemodus** en leg in je foutenlog vast welk pakket (of welk ontbrekend pakket) de oorzaak verraadde.

## Pakketten bekijken in Packet Tracer (simulatiemodus)
In plaats van een packet capture gebruik je de **simulatiemodus**:
1. Klik rechtsonder op **Simulation**. Het venster *Simulation Panel* met de **Event List** verschijnt.
2. Klik op **Edit Filters** en zet alleen de protocollen aan die je nodig hebt, bijvoorbeeld **ARP**, **DHCP**, **ICMP**, **TCP** en **HTTP**. (Zo verdwijnen STP- en CDP-pakketten uit beeld.)
3. Start de test (ping, web browser, `ipconfig /renew`) en druk op **Capture/Forward** (stap voor stap) of **Play**.
4. Klik in de Event List op een pakket (gekleurd vakje in de kolom *Info*) om de inhoud en de beslissingen per OSI-laag te zien. Let op de kolom *Last Device* / *At Device*: waar is het pakket? En wordt het daar **gedropt** (rood kruis)?
5. Met **Reset Simulation** maak je de lijst leeg. Terug naar normaal: **Realtime**.

## Ontwerp
```
PC1, PC2 (VLAN 10), PC3 (VLAN 20), SRV1 (VLAN 50) - SW1 - G0/0 R1 (trunk; .1 in VLAN 10, 20 en 50)
                                                    R1 G0/1 10.0.12.1 --- R2 G0/0 10.0.12.2
                                                                          R2 G0/1 192.168.30.1 - SRV2 192.168.30.10
                                                    R1 G0/2 = internet (203.0.113.2)
```
| Apparaat | Poort | Adres | Gateway |
|---|---|---|---|
| PC1 | SW1 Fa0/2, VLAN 10 | 192.168.10.11/24 | 192.168.10.1 |
| PC2 | SW1 Fa0/3, VLAN 10 | 192.168.10.12/24 | 192.168.10.1 |
| PC3 | SW1 Fa0/4, VLAN 20 | via DHCP | 192.168.20.1 |
| SRV1 (intranet, http poort 80) | SW1 Fa0/5, VLAN 50 | 192.168.50.10/24 | 192.168.50.1 |
| SRV2 (archief) | R2 G0/1 | 192.168.30.10/24 | 192.168.30.1 |

- De **DHCP-server** voor VLAN 20 is **R2** (centrale DHCP-server). R1 moet DHCP-verzoeken uit VLAN 20 doorsturen naar R2 (10.0.12.2).
- Routering statisch. Internet test je met 8.8.8.8.

## Toegang
- Routers en switch: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- PC's: **Desktop** > **Command Prompt**, **IP Configuration** of **Web Browser**.
- Servers: tabblad **Services** (en **Desktop** > **IP Configuration**).
- Druk na het openen één keer op **Fast Forward Time** (onderaan).

## Opdrachten
1. Bekijk voor elke klacht de pakketten in de simulatiemodus terwijl je de fout reproduceert. Handige tests: `ping`, de **Web Browser** naar `http://192.168.50.10`, en op PC3 `ipconfig /renew`.
2. Zoek en herstel de 4 fouten. Houd een **foutenlog** bij:

| # | Klacht | Waar keek je (apparaat/link) | Wat zag je in de simulatie? | Oorzaak | Oplossing | Hoe geverifieerd |
|---|---|---|---|---|---|---|
| 1 | | | | | | |
| 2 | | | | | | |
| 3 | | | | | | |
| 4 | | | | | | |

3. Toon aan het eind aan dat PC2 internet heeft, PC3 een adres krijgt, het intranet in de browser verschijnt en SRV2 bereikbaar is.

### Reflectie
1. Wat is het verschil tussen "geen antwoord" en een TCP-RST? Wat betekent elk?
2. Welk adres stond er als afzender in het ICMP-bericht bij de SRV2-klacht, en wat vertelt dat je?

Je docent bespreekt daarna je foutenlog.

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
