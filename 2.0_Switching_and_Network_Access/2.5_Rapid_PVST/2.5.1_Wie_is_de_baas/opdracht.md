# Lab 2.5.1 - Wie is de baas?

CCNA 200-301 v2.0 - leerdoel 2.5. Configuratie- en verkenningslab.

Packet Tracer-bestand: [2.5.1_wie_is_de_baas.pkt](2.5.1_wie_is_de_baas.pkt)

**Leerdoel (CCNA 200-301 v2.0, 2.5):** Rapid PVST+ configureren: root port, root bridge (primary/secondary) en andere poortnamen, port states en roles.

## Scenario
Transportbedrijf De Snelweg heeft een nieuw switchnetwerk: twee distributieswitches (DSW1, DSW2) en een access-switch (ASW1). Alle switches zijn met elkaar verbonden (redundantie), en tussen DSW1 en DSW2 liggen zelfs **twee** kabels. Rapid PVST+ draait met de standaardprioriteiten. De netwerkarchitect wil:
- **DSW1** als root bridge voor **VLAN 10** (en reserve voor VLAN 20);
- **DSW2** als root bridge voor **VLAN 20** (en reserve voor VLAN 10).
Zo worden beide uplinks van ASW1 gebruikt (loadbalancing per VLAN).

## Netwerk
```
   SRV20 (V20) - Fa0/4 DSW1 Fa0/1 ==link A== Fa0/1 DSW2 Fa0/4 - SRV10 (V10)
                       DSW1 Fa0/3 ==link B== Fa0/3 DSW2
                       DSW1 Fa0/2          DSW2 Fa0/2
                               \          /
                          ASW1 Fa0/1    Fa0/2
                          ASW1 Fa0/3 PC1 (V10)   Fa0/4 PC2 (V20)
```
| Host | Adres | VLAN |
|---|---|---|
| PC1 | 192.168.10.11/24 | 10 |
| SRV10 | 192.168.10.100/24 | 10 |
| PC2 | 192.168.20.11/24 | 20 |
| SRV20 | 192.168.20.100/24 | 20 |

Alle links tussen switches zijn trunks (VLAN 10 en 20). De hostpoorten hebben al PortFast (zie leerdoel 2.2).

## Toegang
- Switches: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- PC's en servers: **Desktop** > **Command Prompt**.
- Druk na het openen en na elke STP-wijziging op **Fast Forward Time** (onderaan), zodat spanning tree is uitgerekend voordat je kijkt.

## Opdrachten

### Deel 1 - Theorie
1. Waaruit bestaat de bridge-ID, en hoe wordt de root bridge gekozen? Wat is de *sys-id-ext*?
2. Hoe kiest een switch zijn root port (noem de drie tie-breakers in volgorde)?
3. Welke poortrollen en -states kent RSTP? Wat is het verschil tussen een *alternate* en een *backup* port?
4. Wat is de standaard path cost van een 10, 100 en 1000 Mbit/s-link (short method)? Welke cost zie je in Packet Tracer op de Fa-poorten?

### Deel 2 - De standaardsituatie analyseren
1. Bekijk op elke switch `show spanning-tree vlan 10` en `show spanning-tree vlan 20`. Welke switch is root, en waarom die? Is dat een bewuste keuze van de architect?
2. Teken de topologie en zet bij elke poort de rol (Root, Desg, Altn) en de state (FWD, BLK) voor VLAN 10.
3. Welke kabels worden niet gebruikt voor VLAN 10, en welke voor VLAN 20? Welke uplink van ASW1 doet helemaal niets? Wat zou er gebeuren als er later een switch met een lager MAC-adres bij komt?

### Deel 3 - Root bridge per VLAN
1. Maak DSW1 root **primary** voor VLAN 10 en root **secondary** voor VLAN 20. Doe op DSW2 het omgekeerde.
2. Controleer met `show spanning-tree vlan 10` en `show spanning-tree vlan 20` op alle switches. Welke uplink van ASW1 is nu per VLAN de root port?
3. Bekijk `show running-config | include spanning-tree vlan`. Wat heeft `root primary` en `root secondary` eigenlijk geconfigureerd?

### Deel 4 - De dubbele link tussen DSW1 en DSW2
1. Welke van de twee links (Fa0/1 of Fa0/3) gebruikt DSW2 voor VLAN 10 als root port, en waarom (welke tie-breaker)?
2. Zorg dat DSW2 voor VLAN 10 de **andere** link gebruikt door op **DSW1** de port-priority van Fa0/3 voor VLAN 10 te verlagen. Waarom moet dat op DSW1 en niet op DSW2?
3. Bonus: wat zou er gebeuren als je in plaats daarvan op DSW2 de cost van Fa0/1 verhoogt?

### Deel 5 - Failover
1. Start op PC1 `ping -n 40 192.168.10.100` en zet direct daarna op ASW1 de uplink naar DSW1 uit (`interface FastEthernet0/1`, `shutdown`). Hoeveel pings gaan verloren? Bekijk `show spanning-tree vlan 10` op ASW1. Zet de poort weer aan (`no shutdown`).
2. **Vergelijk:** zet op alle drie de switches `spanning-tree mode pvst` (klassieke STP) en herhaal de proef. Hoeveel pings gaan er nu verloren, en waarom? Zet daarna alles terug op `spanning-tree mode rapid-pvst`.
3. **Vergelijk:** haal PortFast weg op de poort van PC1 (ASW1 Fa0/3). Doe op die poort `shutdown` en `no shutdown` en kijk **meteen** met `show spanning-tree interface FastEthernet0/3`. Wat is de state? Herhaal met PortFast. Zet PortFast terug.

> Let op: de klok in Packet Tracer is gesimuleerd. Het aantal verloren pings zegt daarom minder dan op echte apparatuur. Kijk vooral naar de **states** in `show spanning-tree`.

### Deel 6 - Reflectie
1. Waarom is het slim om de root bridge altijd zelf te kiezen in plaats van het aan de MAC-adressen over te laten?
2. Wat is het voordeel van een verschillende root per VLAN?

Je docent bespreekt daarna je antwoorden.

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
