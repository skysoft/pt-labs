# Lab 2.3.1 - Wie zit waar?

CCNA 200-301 v2.0 - leerdoel 2.3. Configuratie- en verkenningslab.

Packet Tracer-bestand: [2.3.1_wie_zit_waar.pkt](2.3.1_wie_zit_waar.pkt)

**Leerdoel (CCNA 200-301 v2.0, 2.3):** de juistheid van netwerkdocumentatie controleren met CDP en LLDP.

## Scenario
Bij architectenbureau De Kaart is de netwerkbeheerder vertrokken zonder documentatie achter te laten. Jij krijgt alleen het beheeradres van switch **SW1** (192.168.1.2). Maak met CDP en LLDP een volledige en juiste documentatie van het netwerk.

**Spelregel:** doe alsof je de topologie in Packet Tracer niet ziet. Werk vanaf SW1 en gebruik alleen wat CDP en LLDP je vertellen. Pas als je een apparaat via CDP of LLDP gevonden hebt, mag je de CLI van dat apparaat openen.

**Let op - nabootsing in Packet Tracer:** SRV1 is in het echt een Linux-server die alleen LLDP spreekt (geen CDP). In Packet Tracer stuurt een server geen LLDP; daarom is SRV1 hier een **router** met CDP uit en LLDP aan. Doe alsof het een server is.

## Toegang
- Routers en switches: klik op het apparaat en open het tabblad **CLI**. Er is geen wachtwoord.
- Pc's: **Desktop → Command Prompt**.
- CDP en LLDP sturen hun berichten om de 60 en 30 seconden. Met **Fast Forward Time** (onderaan) hoef je niet te wachten.

## Opdrachten

### Deel 1 - Theorie
1. Vergelijk CDP en LLDP: wie heeft ze bedacht, staan ze standaard aan op een Cisco-router/switch, wat zijn de standaardtimers (verzendinterval en holdtime)?
2. Op welke OSI-laag werken CDP en LLDP? Kun je via CDP een apparaat zien dat twee switches verderop zit? Waarom (niet)?
3. Welke informatie (TLV's) wisselen ze onder andere uit?

### Deel 2 - Documentatie opbouwen met CDP
1. Bekijk op SW1 `show cdp neighbors` en `show cdp neighbors detail`.
2. Open de CLI van elk gevonden apparaat en herhaal dit, tot je alle netwerkapparaten hebt gevonden.
3. Vul deze tabel in (één regel per kabel tussen twee netwerkapparaten):

| Apparaat | Lokale poort | Buurapparaat | Poort van de buur | IP-adres buur | Capability / platform |
|---|---|---|---|---|---|
| | | | | | |

4. Teken de topologie.
5. PC1 en SRV1 zien jou niet in `show cdp neighbors`. Hoe kom je er toch achter op welke poort ze zitten? (tip: `show mac address-table` op de switches, `show arp` op EDGE)

### Deel 3 - Meer uit CDP halen
1. Welke IOS-versie draait EDGE? Haal het antwoord uit SW1, zonder de CLI van EDGE te openen. (tip: `show cdp entry EDGE`)
2. Wat tonen `show cdp` en `show cdp interface`?
3. Welk platform staat er bij EDGE en bij SW2? Wat zegt dat over de hardware?

### Deel 4 - LLDP
1. Controleer met `show lldp` of LLDP aanstaat. Zet LLDP aan op **alle** routers en switches (behalve INTERNET, dat is de provider).
2. Druk op Fast Forward Time en bekijk `show lldp neighbors` op SW1. Welk extra apparaat zie je nu, en waarom zag CDP dat apparaat niet?
3. Vergelijk de uitvoer van CDP en LLDP: capability-codes, hold-time en Port ID.
4. Bekijk `show lldp neighbors detail`. Welke systeembeschrijving geeft het apparaat op Fa0/4? Wordt er een beheeradres meegestuurd?

### Deel 5 - Beveiliging
De poort Gi0/1 van EDGE gaat naar de provider (internet).
1. Waarom wil je daar geen CDP en LLDP? (tip: kijk op INTERNET met `show cdp neighbors`)
2. Zet CDP en LLDP uit op **alleen die interface** (niet op de hele router). Controleer met `show cdp interface` en `show running-config`.
3. Waarom zet je CDP niet op de hele router uit?

### Deel 6 - Holdtime
1. Zet op SW2 CDP uit op Fa0/1 (alleen die interface).
2. Bekijk op SW1 een paar keer `show cdp neighbors` (druk tussendoor op Fast Forward Time). Wat gebeurt er met de holdtime van SW2, en wanneer verdwijnt SW2 uit de lijst?
3. Zet CDP op SW2 Fa0/1 weer aan.

### Deel 7 - Reflectie
1. Welke informatie uit CDP zou een aanvaller kunnen gebruiken?
2. In welke situatie kies je voor LLDP in plaats van CDP?

Je docent bespreekt daarna je antwoorden.

## Opnieuw beginnen
Open het originele `.pkt`-bestand opnieuw. Sla je eigen werk op onder een andere naam.
