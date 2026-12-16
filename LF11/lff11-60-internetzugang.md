# Technologien zum Internetzugang

**Zielgruppe:** Fachinformatiker/-innen (3. Ausbildungsjahr)
**Lernziele:** Du kannst Zugangstechnologien (DSL, PON, Mobilfunk, Satellit) unterscheiden, ihre Eigenschaften anhand von Netzparametern bewerten und die Funktionen eines Integrated Access Device (IAD) erklären.

---

## 1. Übersicht: ISP, Übertragungsnetz, Zugangsnetz

Ein **ISP (Internet Service Provider)** verbindet Kunden mit dem Internet. Sein Netz besteht aus zwei großen Teilen:

```mermaid
flowchart LR
    K["Kunde<br/>(IAD / Router)"] -- "Zugangsnetz<br/>(letzte Meile)" --> POP["PoP / Vermittlungsstelle<br/>(DSLAM, OLT, Basisstation)"]
    POP -- "Übertragungsnetz<br/>(Aggregation + Backbone)" --> IXP["IXP / Peering / Transit"]
    IXP --> NET(("Internet"))
```

| Begriff | Bedeutung |
|---|---|
| **Zugangsnetz** (Access) | Verbindung zwischen Teilnehmer und dem ersten Netzknoten des ISP (Point of Presence, PoP). Die „letzte Meile“. Medium: Kupfer, Glasfaser, Funk. Hier unterscheiden sich die Technologien. |
| **Übertragungsnetz** (Transport / Core / Backbone) | Hochleistungsnetz zwischen den PoPs und zu anderen Netzen. Fast immer Glasfaser, hohe Kapazität, dient der Bündelung (Aggregation) vieler Kunden. |
| **ISP** | Betreibt Zugangs- und Übertragungsnetz, vergibt IP-Adressen, bietet Dienste (DNS, E-Mail, VoIP, TV). |
| **Peering / Transit** | Übergabe des Verkehrs an andere Netze, z. B. am Internetknoten DE-CIX. |

> **Merke:** Der Engpass für den Kunden liegt meist im **Zugangsnetz**, nicht im Backbone.

---

## 2. Netzparameter

### 2.1 Laufzeitverzögerung, Laufzeit (RTT) und Jitter

Es gibt zwei Ebenen von Parametern:

| Ebene | Parameter | Bezug |
|---|---|---|
| **Nachrichtentechnik** (Schicht 1, Medium) | Bandbreite (Hz), Dämpfung, SNR, Bitfehlerrate, **Signallaufzeit** | bestimmt, welche Bitrate physikalisch möglich ist |
| **IP-Ebene** (Ende-zu-Ende, ITU-T Y.1540) | **Laufzeitverzögerung**, **Laufzeit (RTT)**, **Jitter**, Paketverlust, Datenrate | das spüren Anwendungen |

| Begriff | Englisch | Bedeutung |
|---|---|---|
| **Laufzeitverzögerung** (auch **Latenz**) | *One-Way Delay* | Zeit von Sender zu Empfänger (**einseitig**) |
| **Laufzeit** | *Round Trip Time (RTT)* | Hin- **und** Rückweg. Das misst **`ping`**. |
| **Jitter** | *Delay Variation* | Schwankung der Laufzeitverzögerung von Paket zu Paket |
| **Signallaufzeit** | *Propagation Delay* | rein physikalische Ausbreitung auf dem Medium, nur **ein Anteil** der Laufzeitverzögerung |

> `ping` misst die RTT, **nicht** die einseitige Laufzeitverzögerung. „RTT / 2“ ist nur eine Näherung, da Hin- und Rückweg verschieden belastet sein können (z. B. Upstream ≠ Downstream).

```
Laufzeitverzögerung = Signallaufzeit (Strecke ÷ Ausbreitungsgeschwindigkeit)
                    + Serialisierung (Paketlänge ÷ Datenrate)
                    + Verarbeitung (Router, Modem)
                    + Warteschlange (Queueing, bei Last)
                    [+ bei VoIP/Video: Codec, Paketierung, Jitter-Puffer]
```

**Signallaufzeit:** Ausbreitung in Glas und Kupfer mit ca. 2/3 c ≈ **200.000 km/s** (≈ 5 µs/km). Beispiel: 100 km Glasfaser → **0,5 ms** einseitig.

**Beeinflussbar im Zugangsnetz?**

| Anteil | Beeinflussbar? |
|---|---|
| Signallaufzeit | **Nein** (Medium und Weglänge, bei Satelliten Bahnhöhe). Nur kürzerer Weg (CDN, nähere Server) hilft. |
| Serialisierung | **Ja**, durch höhere Datenrate, vor allem im Upstream |
| Warteschlange | **Ja, am stärksten**: QoS/Priorisierung (DSCP) im IAD, kleinere Puffer gegen Bufferbloat |
| Technologieabhängig | DSL: Interleaving erhöht, Fastpath senkt. PON: Upstream-Zuteilung (DBA). Mobilfunk: Scheduler. |

**Relevanz:** VoIP und Videokonferenz brauchen eine geringe Laufzeitverzögerung (ITU-T G.114: bis 150 ms einseitig unkritisch, über 400 ms inakzeptabel) und wenig Jitter. Video on Demand und Live-Streaming sind kaum betroffen, weil Puffer von Sekunden Verzögerung und Jitter ausgleichen.

### 2.2 Datenrate und Bandbreite

| Begriff | Einheit | Bedeutung |
|---|---|---|
| **Datenrate** (Bitrate, Durchsatz) | bit/s (Mbit/s, Gbit/s) | Menge an Daten pro Zeit, die tatsächlich oder maximal übertragen wird. |
| **Bandbreite** (physikalisch) | Hertz (Hz) | Breite des nutzbaren **Frequenzbereichs** eines Kanals. Je größer, desto höhere Datenrate ist möglich (Shannon). |

Im Alltag wird „Bandbreite“ oft fälschlich für die maximale Datenrate benutzt. Fachlich korrekt: Die Bandbreite (Hz) **begrenzt** die mögliche Datenrate (bit/s). Zusätzlich unterscheidet man die vom Provider beworbene (*„bis zu“*), die physikalische (Sync-Rate) und die tatsächlich erreichte Datenrate (Durchsatz, Goodput).

**Rechenbeispiel:** 1,5 GB laden bei 100 Mbit/s
1,5 GB = 12.000 Mbit → 12.000 Mbit / 100 Mbit/s = **120 s** (ohne Protokoll-Overhead).

### 2.3 Einfluss auf verschiedene Inhalte

| Anwendung | Datenrate | Latenz | Jitter / Verlust | Anmerkung |
|---|---|---|---|---|
| **Webseiten** | mittel | **hoch relevant** | gering | Viele kleine Anfragen (DNS, TCP-/TLS-Handshake, Nachladen) → Latenz bestimmt gefühlte Ladezeit. |
| **Dateidownload / Backup** | **sehr hoch relevant** | gering | gering | Große Datenmengen, Dauer ≈ Größe / Datenrate. Upload-Rate bei Backups beachten. |
| **VoIP** | gering (ca. 64–100 kbit/s) | **sehr hoch relevant** (< 150 ms einseitig, ITU-T G.114) | **sehr hoch relevant** | Echtzeit, keine Zwischenspeicherung möglich. |
| **Video on Demand** | **hoch relevant** (SD ~3, HD ~5–8, 4K ~15–25 Mbit/s) | gering | gering | Puffer und adaptive Bitrate gleichen Schwankungen aus. |
| **Live-Streaming** | hoch | mittel | mittel | Kleiner Puffer, Verzögerung zum Live-Ereignis steigt bei Schwankungen. |
| **Videokonferenz / Online-Gaming** | mittel, Upload wichtig | **sehr hoch relevant** | **sehr hoch relevant** | Interaktiv wie VoIP, zusätzlich Video-Datenrate. |

---

## 3. Shared Medium und Vermittlungsverfahren

### 3.1 Shared Medium

Bei einem **Shared Medium** teilen sich mehrere Teilnehmer dieselbe physikalische Übertragungskapazität. Folge: Datenrate und Latenz hängen von der **Auslastung durch andere** ab.

| Technologie | Geteilt wird … |
|---|---|
| DSL | Kupferleitung ist **exklusiv** (Punkt-zu-Punkt), geteilt wird erst hinter dem DSLAM (Aggregation). |
| PON | Faser und Splitter (z. B. 1:32 oder 1:64), Upstream per Zeitschlitz. |
| Mobilfunk | Funkzelle (Frequenzen der Basisstation). |
| Satellit | Strahlkeule (*Beam*) des Satelliten. |

### 3.2 Zeitschlitz- vs. Paketvermittlung

```
Zeitschlitzverfahren (TDM / TDMA)      Paketvermittlung (statistisches Multiplexen)
┌────┬────┬────┬────┬────┬────┐        ┌──┬────┬─┬───┬──┬─────┬─┬──┐
│ A  │ B  │ C  │ A  │ B  │ C  │        │A1│ B1 │ │C1 │A2│ B2  │ │A3│
└────┴────┴────┴────┴────┴────┘        └──┴────┴─┴───┴──┴─────┴─┴──┘
feste Slots pro Teilnehmer              Pakete beliebiger Länge, nach Bedarf
```

| | Zeitschlitz (TDM/TDMA) | Paketvermittlung |
|---|---|---|
| Zuteilung | fest oder reserviert | dynamisch nach Bedarf |
| Latenz / Jitter | **konstant, planbar** | schwankend (Warteschlangen) |
| Auslastung | Leerlauf verschwendet Kapazität | **effizient** |
| Beispiele | ISDN, GPON-Upstream (mit dynamischer Zuteilung, DBA), GSM | IP, Ethernet, LTE/5G-Scheduler |

Moderne Netze nutzen meist **beides**: Funk-/PON-Zugang teilt per Zeitschlitz zu, transportiert aber IP-Pakete.

---

## 4. Zugangstechnologien

### 4.1 DSL (Digital Subscriber Line)

Nutzt die vorhandene **Kupfer-Doppelader** des Telefonnetzes. Oberhalb des Sprachbandes werden Frequenzen für Daten genutzt (Frequenzmultiplex, Modulation **DMT**).

```
 Kunde                                         Vermittlungsstelle / HVt
┌───────────────┐   Kupfer-Doppelader   ┌──────┐         ┌───────┐
│ IAD mit       ├──────────────────────►│ APL/ │         │ DSLAM │──► Aggregation ──► BNG ──► Internet
│ DSL-Modem     │   (bis ca. 1–5 km)    │ KVz  ├────────►│       │
└───────────────┘                       └──────┘         └───────┘
```

```mermaid
flowchart LR
    IAD["IAD / DSL-Modem"] -- "Kupfer" --> KVZ["KVz mit VDSL-DSLAM<br/>(FTTC)"]
    KVZ -- "Glasfaser" --> HVT["HVt / Aggregation"]
    HVT --> BNG["BNG (PPPoE-Terminierung)"] --> I(("Internet"))
```

| Variante | Downstream / Upstream | Hinweise |
|---|---|---|
| ADSL2+ | bis 24 / 3,5 Mbit/s | bis ca. 5 km, DSLAM meist in der Vermittlungsstelle |
| VDSL2 | bis 100 / 40 Mbit/s | DSLAM im Kabelverzweiger (**FTTC**), Kupfer nur wenige 100 m |
| VDSL2 Vectoring / Super-Vectoring (35b) | bis 250 / 40 Mbit/s | Vectoring kompensiert **Übersprechen** (Crosstalk) zwischen Adern |
| G.fast | bis ca. 1 Gbit/s | sehr kurze Kupferstrecke (< 250 m), meist **FTTB** |

**Physikalische Einflüsse:** Je länger die Leitung, desto höher die **Dämpfung** und desto geringer die Datenrate. Störungen: Übersprechen, Einstreuungen.
**Asymmetrisch:** Downstream > Upstream.
**Latenz:** typisch 10–30 ms zum ersten Router; *Interleaving* (Fehlerschutz) erhöht die Latenz, *Fastpath* senkt sie.
**Vorteil:** vorhandene Infrastruktur; **Nachteil:** Datenrate hängt von Leitungslänge ab.

### 4.2 PON (Passive Optical Network) – Glasfaser

**Punkt-zu-Mehrpunkt** per Glasfaser ohne aktive Komponenten im Feld. Ein Port der **OLT** versorgt über einen **passiven Splitter** viele Kunden.

```
                                        ┌── ONT ── IAD (Kunde 1)
 OLT ────── Glasfaser ─────► Splitter ──┼── ONT ── IAD (Kunde 2)
 (Vermittlungs-   (bis 20 km)  1:32/64  └── ONT ── IAD (Kunde 3)
  stelle)
 
 Downstream: Broadcast an alle (verschlüsselt, ONT filtert)
 Upstream:   TDMA – jeder ONT bekommt Zeitschlitze von der OLT (DBA)
```

| Begriff | Bedeutung |
|---|---|
| **OLT** | Optical Line Terminal, Gegenstelle des Providers |
| **ONT / ONU** | Optical Network Terminal/Unit, Abschluss beim Kunden (ONT sitzt beim Kunden, ONU z. B. im Gebäude) |
| **Splitter** | passiv, teilt das Licht (kein Strom nötig) |
| **FTTH / FTTB / FTTC** | Glasfaser bis in die Wohnung / ans Gebäude / an den Kabelverzweiger |

| Standard | Datenrate gesamt (Down/Up) | Hinweis |
|---|---|---|
| GPON | 2,488 / 1,244 Gbit/s | Wellenlängen: 1490 nm down, 1310 nm up |
| XG-PON / XGS-PON | 10 / 2,5 bzw. 10 / 10 Gbit/s | gleiche Faser, Koexistenz mit GPON möglich |

Diese Datenrate wird **geteilt** (Shared Medium). Bei 1:32 Split und gleichzeitiger Volllast stehen ca. 2488 / 32 ≈ **78 Mbit/s** je Teilnehmer zur Verfügung. Da selten alle gleichzeitig senden, sind in der Praxis deutlich höhere Spitzenraten möglich.
**Latenz:** sehr niedrig (typisch 1–5 ms), Jitter gering.
**Alternative:** *Active Ethernet / P2P*, jeder Kunde hat eine eigene Faser zum Verteiler.

### 4.3 Mobilfunk (LTE / 5G)

Das Gebiet ist in **Funkzellen** aufgeteilt. Jede Zelle wird von einer **Basisstation** (LTE: eNodeB, 5G: gNodeB) versorgt, die per Glasfaser/Richtfunk an das Kernnetz (Core) angebunden ist.

```
   📱 Endgerät / Router        Funkschnittstelle        Basisstation
        │  ))))))))))))))))))))))))))))))))))))))))))))  │ gNodeB / eNodeB
        │          (geteilte Zelle: OFDMA, Scheduler)     │
        └────────────────────────────────────────────────┘
                                                          │ Glasfaser / Richtfunk
                                                      Mobilfunk-Core ──► Internet
```

| | LTE (4G) | 5G NR |
|---|---|---|
| Datenrate (praktisch) | ca. 20–150 Mbit/s | ca. 100–1000 Mbit/s |
| Latenz | 30–50 ms | 10–20 ms (Ziel URLLC: ~1 ms) |
| Zugriff | OFDMA/SC-FDMA, Scheduler verteilt Ressourcen in ms | zusätzlich flexible Zeitschlitze, Beamforming |

**Einflüsse:** Entfernung zur Basisstation, Hindernisse, Wetter, **Auslastung der Zelle** (Shared Medium), Bewegung. Die Datenrate **schwankt** daher stark.
**Nutzung als Festnetzersatz:** *Fixed Wireless Access* mit stationärem Router und Außenantenne.

### 4.4 Satellitengestützt

Das Endgerät kommuniziert über eine Antenne mit einem Satelliten, der den Verkehr zu einer **Bodenstation** (Gateway) mit Internetanbindung weiterleitet. Entscheidend ist die **Bahnhöhe** des Satelliten, denn sie bestimmt Signallaufzeit, Abdeckung und Aufwand.

```
 Höhe über der Erde
 
 35.786 km ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ 🛰️ GEO  (feststehend über dem Äquator, wenige Satelliten)
 
 ca. 8.000 km ─ ─ ─ ─ ─ ─ ─ ─ 🛰️ MEO  (z. B. O3b mPOWER)
 
 500–1.200 km ─ ─ ─ ─ ─ ─ ─ ─ 🛰️🛰️🛰️ LEO (Starlink ca. 550 km, OneWeb ca. 1.200 km; Tausende Satelliten, ziehen am Himmel)
 
 🌍 Erde
```

```mermaid
flowchart LR
    K["Kunde<br/>Antenne"] -- "Uplink" --> S["Satellit<br/>(LEO: ca. 550 km<br/>GEO: ca. 36.000 km)"]
    S -- "Downlink" --> G["Gateway /<br/>Bodenstation"]
    S -. "LEO: optional per Laser<br/>zu Nachbarsatelliten (ISL)" .-> S2["Satellit"]
    G --> I(("Internet"))
```

| Merkmal | **GEO** (geostationär) | **LEO** (Low Earth Orbit) |
|---|---|---|
| Höhe | ca. **35.786 km** | ca. **500–1.200 km** |
| Position am Himmel | **fest**, Antenne starr ausgerichtet | Satellit überfliegt in Minuten, **Antenne muss nachführen** (Phased-Array), Wechsel (*Handover*) zwischen Satelliten |
| Anzahl für Abdeckung | wenige (3 für fast global) | **sehr viele** (Konstellation, Tausende) |
| Signallaufzeit (einseitig, Kunde → Satellit → Gateway) | ca. **240 ms** | ca. **4–10 ms** |
| **RTT** (`ping`) | ca. **500–700 ms** | ca. **25–60 ms** |
| Jitter | hoch bis mittel, Wetter, Retransmissions | mittel, durch Handover und wechselnde Pfade |
| Datenrate | oft wenige bis ca. 100 Mbit/s je Beam | oft 50–300 Mbit/s |
| Beispiele | Viasat, Eutelsat KA-SAT, Hughes | **Starlink**, OneWeb, Amazon Kuiper |
| Eignung VoIP/Video-Konferenz | **eingeschränkt** (Verzögerung zu hoch, Echo, Gesprächsabrisse) | **gut** |
| Eignung VoD/Download | gut (Datenrate zählt, hohe RTT bremst TCP, daher Beschleuniger PEP) | gut |

**Einordnung der Laufzeit:** Die Signallaufzeit lässt sich bei Satelliten **nicht beeinflussen**, denn sie folgt aus der Bahnhöhe (Strecke ÷ Lichtgeschwindigkeit). Beim GEO ist die Strecke Kunde → Satellit → Gateway ca. 72.000 km, hin und zurück ca. 144.000 km, das ergibt rund 480 ms nur für die Ausbreitung. LEO ist rund **65-mal näher**, daher sinkt diese Verzögerung auf wenige Millisekunden. Die restliche Verzögerung entsteht durch Verarbeitung und Warteschlangen im Gateway, im Satelliten und im Netz des Anbieters. Bei LEO ohne Laser-Verbindungen zwischen den Satelliten (ISL) müssen Daten zudem über ein Gateway in Sichtweite fließen.

**Weitere Einflüsse:** Wetter (Regendämpfung, besonders im Ka-Band), freie Sicht zum Himmel, **Shared Medium** (Kapazität pro Strahl/Zelle wird geteilt).
**Typische Einsätze:** ländliche Gebiete ohne DSL/Glasfaser, Schiffe, Flugzeuge, Katastrophenfall.

> **Merke:** GEO = hoch, fest, **hohe Latenz**. LEO (z. B. Starlink) = niedrig, bewegt sich, **geringere Latenz**, aber aufwendige Konstellation und Handover.

### 4.5 Einstufung: Wie stark beeinflusst die Technologie die Parameter?

Bewertung: ●●● = sehr gut / geringe Einschränkung, ●○○ = deutliche Einschränkung

| Parameter | DSL (VDSL2) | PON (GPON) | Mobilfunk (LTE/5G) | Satellit GEO | Satellit LEO |
|---|---|---|---|---|---|
| **Datenrate** | ●●○ (abhängig von Leitungslänge) | ●●● | ●●○ (schwankend) | ●○○–●●○ | ●●○ |
| **Laufzeitverzögerung** | ●●○ | ●●● | ●●○ (5G: ●●●) | ●○○ | ●●○ |
| **Jitter** | ●●○ | ●●● | ●○○–●●○ | ●○○ | ●●○ |
| **Symmetrie (Up = Down)** | ○ asymmetrisch | ●●○ (XGS-PON: symmetrisch) | ○ asymmetrisch | ○ asymmetrisch | ○ asymmetrisch |
| **Shared Medium** | nur ab Aggregation | Faser/Splitter | **Zelle** | **Beam** | **Beam** |
| **Wetter-/Standorteinfluss** | gering | keine | mittel | hoch | mittel |
| **VoIP-Eignung** | gut | sehr gut | gut | eingeschränkt | gut |

---

## 5. Integrated Access Device (IAD)

Ein **IAD** (z. B. FRITZ!Box, Speedport) vereint mehrere Geräte in einem Gehäuse: **Zugangsmodem, Router, Switch, WLAN-Access-Point, VoIP-Telefonanlage** und mehr.

### 5.1 Aufbau

```
                ┌─────────────────────────────────────────────┐
  WAN-Seite     │  Prozessor (SoC) + RAM + Flash (Firmware)    │   LAN-Seite
 ┌──────────┐   │ ┌─────────┐  ┌──────────┐  ┌──────────────┐ │  ┌────────────┐
 │ DSL      │───┼►│ Modem   │  │ Router   │  │ Switch       │─┼─►│ LAN 1–4    │
 │ oder     │   │ │ (DSL /  │─►│ NAT,     │─►│ (Layer 2)    │ │  └────────────┘
 │ Glasfaser│   │ │  ONT/   │  │ Firewall,│  └──────────────┘ │  ┌────────────┐
 │ (ONT/SFP)│   │ │  WAN)   │  │ DHCP,    │  ┌──────────────┐ │  │ WLAN       │
 └──────────┘   │ └─────────┘  │ PPPoE    │─►│ WLAN-AP      │─┼─►│ (2,4/5 GHz)│
                │              └────┬─────┘  └──────────────┘ │  └────────────┘
                │              ┌────▼─────┐                    │  ┌────────────┐
                │              │ VoIP/SIP │────────────────────┼─►│ Analog/DECT│
                │              └──────────┘                    │  └────────────┘
                └─────────────────────────────────────────────┘
```

- **Hardware:** SoC/CPU, RAM, Flash, Netzteil, Anschlüsse (DSL/WAN, LAN, USB, TAE/FXS, DECT), Antennen
- **Software:** Linux-basierte **Firmware** mit Weboberfläche (Konfiguration, Updates, Fernwartung durch ISP über **TR-069**)

### 5.2 Funktionen

#### DSL-Modem
Wandelt digitale Daten in analoge DSL-Signale (Modulation **DMT**) und zurück. Beim Start findet das **Training** statt (Aushandlung der Sync-Rate je nach Leitungsqualität), erkennbar an der blinkenden, dann stetigen DSL-LED.

#### Glasfaseranschluss
Bei FTTH endet die Glasfaser an der **ONT**. Varianten:
- **Externe ONT** mit Ethernet-Ausgang → IAD nutzt WAN-Port (Ethernet).
- **Integrierte ONT** im IAD bzw. **SFP-Modul** (GPON-SFP) im IAD.
Der Anschluss erfolgt meist mit **SC/APC**-Steckern (grün, schräg geschliffen, geringe Rückflussdämpfung). Die ONT wird dem Kunden über **Seriennummer** zugeordnet.

#### WAN/LAN
- **WAN:** Verbindung zum ISP, öffentliche IP-Adresse (oder **CGNAT / DS-Lite** ohne öffentliche IPv4)
- **LAN:** privates Netz (z. B. 192.168.178.0/24), IAD arbeitet als **DHCP-Server** und DNS-Weiterleiter

#### NAT-Router
Arbeitet auf Layer 3, verbindet LAN und WAN. **NAT/PAT (NAPT)** übersetzt private IP-Adressen und Ports auf die eine öffentliche IP-Adresse:

```
Client 192.168.178.20:51000 ──►  IAD  ──► 203.0.113.5:40001 ──► Server
                                  (NAT-Tabelle merkt sich die Zuordnung)
```
Eingehende Verbindungen sind ohne **Portweiterleitung** (Port Forwarding) nicht möglich.

#### Switch
Der integrierte Switch (Layer 2) verbindet die LAN-Ports anhand der **MAC-Adresstabelle** und leitet Frames nur an den Zielport weiter (keine Kollisionen, Vollduplex).

#### PPPoE
**Point-to-Point Protocol over Ethernet**: Der Router baut eine authentifizierte Verbindung zum **BNG/BRAS** des Providers auf.

1. **Discovery-Phase:** `PADI` (Client sucht) → `PADO` (Server bietet an) → `PADR` (Client fordert an) → `PADS` (Server bestätigt, Session-ID)
2. **Session-Phase:** LCP (Verbindungsparameter) → **Authentifizierung** (PAP/CHAP, Benutzername und Passwort) → IPCP (IP-Adresse, DNS)

Der Overhead beträgt 8 Byte, daher **MTU = 1492** statt 1500 (MSS 1452). Viele ISPs trennen die Sitzung zwangsweise nach 24 h, die IP-Adresse wechselt dann.

#### VoIP
Das IAD fungiert als **SIP-Client** und **ATA** (Analog Telephone Adapter): Es registriert sich beim **SIP-Registrar** des Providers, nimmt Telefone (TAE/FXS, DECT, ISDN-S0 intern) an und überträgt die Sprache als **RTP**-Pakete (Codecs z. B. G.711, G.722). Wichtig:
- **QoS/Priorisierung** der Sprachpakete (z. B. DSCP EF), damit Downloads die Gespräche nicht stören
- Signalisierung (SIP, Port 5060) und Medien (RTP, dynamische Ports) müssen die NAT/Firewall passieren

#### dynDNS
Hat der Anschluss eine **wechselnde öffentliche IP-Adresse**, trägt ein DynDNS-Client im IAD die aktuelle Adresse bei einem Anbieter ein (Update-URL mit Zugangsdaten, kurze TTL). Der Dienst bleibt über einen festen Namen (FQDN, z. B. `meinhaus.example.net`) erreichbar, etwa für VPN oder einen Heimserver.
**Voraussetzung:** öffentliche IPv4-Adresse (bei CGNAT/DS-Lite nicht erreichbar, hier hilft IPv6 oder ein VPN-Relay).

#### Firewall
Stateful-Packet-Inspection-Firewall: Sie merkt sich ausgehende Verbindungen und lässt **nur die zugehörigen Antwortpakete** zu. **Unaufgeforderter eingehender Verkehr wird verworfen.**
- Freigaben über **Portfreigaben** oder UPnP/PCP
- Zusatzfunktionen: Filter, Gastnetz, „Exposed Host“ (alles an ein Gerät weiterleiten, riskant)
Die Firewall schützt die **Netzgrenze**, ersetzt aber keinen Endgeräteschutz.

---

## 6. Zusammenfassung

- Das **Zugangsnetz** bestimmt meist Datenrate und Latenz des Kunden; das **Übertragungsnetz** bündelt den Verkehr.
- **Laufzeitverzögerung/Latenz** (einseitig) ≠ **Laufzeit/RTT** (Hin- und Rückweg, `ping`) ≠ **Signallaufzeit** (nur Ausbreitung); **Datenrate** (bit/s) ≠ **Bandbreite** (Hz).
- Webseiten, VoIP, Videokonferenz → **Latenz/Jitter**; Downloads, VoD → **Datenrate**.
- **DSL:** Kupfer, abhängig von Leitungslänge; **PON:** Glasfaser, shared, TDMA im Upstream; **Mobilfunk:** Zelle als Shared Medium; **Satellit:** GEO hohe, LEO moderate Latenz.
- Das **IAD** kombiniert Modem/ONT, Router (NAT, PPPoE, DHCP), Switch, WLAN, VoIP, DynDNS-Client und Firewall.

**Weiter geht's:** Teste dein Wissen mit dem Moodle-Test (`moodle_test_internetzugang.xml`).