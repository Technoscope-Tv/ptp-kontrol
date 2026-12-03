# Technoscope PTP Monitor · Handbuch {#baslangic}

Windows 10 / 11 · by Kamil Özgen · Technoscope

![Hauptfenster](../ekran/ptp-de-acik.png)

## Wofür? {#ne}

Das Programm hört die **PTP-Uhren (IEEE 1588)** im Netz mit: welches Gerät Grandmaster ist, wie viele Master es gibt, welche Domain und welches Profil genutzt werden und ob die Nachrichten regelmäßig ankommen. Gemacht für die schnelle Fehlersuche in SMPTE-ST-2110-, AES67- und Dante-Netzen.

Das Programm **hört nur mit**. Ohne Master-Modus wird nichts ins Netz gesendet. Keine Installation nötig.

> Ein Diagnosewerkzeug, kein Messgerät. Wegen Windows-Software-Zeitstempeln ist keine Offset-Messung im Nanosekundenbereich möglich. Die Spalten „Ca. Abw.“ und „Jitter“ geben einen Anhaltspunkt im Millisekundenbereich.

## Schnellstart {#hizli}

1. Zip herunterladen und entpacken, exe doppelklicken. Administratorrechte mit **Ja** bestätigen (Firewall-Regel für UDP 319/320).
2. Unter **Netzwerkkarte** die Karte im PTP-Netz wählen.
3. Läuft auf diesem PC Dante Controller oder Dante Virtual Soundcard, **„Dante Controller … läuft“** ankreuzen.
4. **Mithören starten** klicken. Grandmaster und Geräte erscheinen nach wenigen Sekunden.

> Meldet Windows „unbekannter Herausgeber“: **Weitere Informationen → Trotzdem ausführen**.

## Netzwerkkarte {#kart}

- Alle Kabel- und WLAN-Karten werden mit IP-Adressen angezeigt. VLANs, die in Windows als eigene virtuelle Adapter erscheinen, sind ebenfalls wählbar.
- Auf der gewählten Karte tritt das Programm 224.0.1.129 (PTP), 224.0.1.130–132 (PTPv1-Subdomains) und 224.0.0.107 (Peer-to-Peer) bei.
- Unter der Karte stehen IP, Maske und MAC-Adresse.

## Dante und geteilte Ports {#dante}

PTP nutzt die UDP-Ports 319 und 320. Dante Controller und Dante Virtual Soundcard öffnen diese Ports ebenfalls.

- **Kästchen angekreuzt:** Ports werden geteilt geöffnet; das Programm läuft neben der Dante-Software.
- **Kästchen nicht angekreuzt:** Ports werden exklusiv geöffnet. Belegt ein anderes Programm sie, nennt das Programm dessen Namen und empfiehlt das Kästchen.
- Lassen sich die Ports auch geteilt nicht öffnen, belegt ein anderes Programm sie exklusiv; dieses Programm schließen.

## Übersicht und Tabelle {#tablo}

Die **Übersicht** zeigt je Domain den besten Master laut BMCA: wahrscheinliches Profil, Grandmaster-ID und Hersteller, Priority 1/2, Clock Class, Genauigkeit, Zeitquelle, Sync- und Announce-Rate, One-/Two-Step und Anzahl der Clients.

**Tabellenspalten:**

| Spalte | Bedeutung |
|---|---|
| Rolle | Master (sendet Announce), Client (sendet Delay_Req / Pdelay), Dieser PC (Master-Modus) |
| Domain | PTPv2-Domain oder PTPv1-Subdomain (z. B. `_DFLT`) |
| Clock ID / Hersteller | Uhrenkennung; Hersteller, wenn aus einer MAC-Adresse abgeleitet |
| P1/P2, Class, Genauigkeit | Grandmaster-Daten aus der Announce-Nachricht |
| Sync/s, Ann./s | Nachrichten pro Sekunde (bei Clients Delay_Req-Rate) |
| Ca. Abw. | Ungefähre Differenz zwischen PTP-Zeit und Uhr dieses Computers. `1970`: Grandmaster nicht auf Echtzeit gestellt |
| Jitter | Streuung der Sync-Ankunftsabstände |

- **Grüne Zeile:** bester Master der Domain.
- **Rote Zeile:** konkurrierender oder stummer Master.
- **Nach Excel** speichert die Tabelle als farbige `.xlsx`; **Liste leeren** setzt die Zähler zurück.

Das wahrscheinliche Profil ergibt sich aus Domain und Nachrichtenintervallen: Domain 127 + 4 Announce/s → SMPTE ST 2059-2; Domain 0 + 8 Sync/s → AES67 / Dante PTPv2; PTPv1 → Dante-Standard.

## Warnungen {#uyarilar}

- **Mehrere Grandmaster:** In derselben Domain melden sich verschiedene Grandmaster. Normalerweise wird der Verlierer passiv; sonst ist eine Domain-/Profileinstellung falsch.
- **Keine Announce-Nachrichten:** seit 3 Announce-Intervallen nichts empfangen (Kabel, Switch, IGMP oder GM-Ausfall).
- **Clock Class:** 248 freilaufend (keine Referenz), 7/14 Holdover, 52/58/187/193 degradiert.
- **Sync zu selten:** weniger als die Hälfte der erwarteten Sync-Nachrichten; möglicher Paketverlust oder IGMP-Problem.
- **PTP-Zeit 1970:** Grandmaster nicht an Echtzeit gebunden. Für Sync kein Problem; für Zeitstempel GM an GPS/NTP anbinden.
- **Mehrere Domains / PTPv1 + PTPv2:** zur Information; mit Dante-AES67-Modus erscheinen beide.

## Master-Modus (Simulator) {#master}

Macht den Computer vorübergehend zum PTPv2-Grandmaster, wenn vor Ort noch keiner vorhanden ist: sendet Announce, Sync und Follow_Up und beantwortet Delay_Req mit Delay_Resp.

1. Zuerst Mithören starten.
2. Profil (AES67, ST 2059-2, IEEE 1588 Standard), Domain, Priority 1/2 und Class wählen.
3. **Master starten** klicken und die Warnung bestätigen.

- Standard **P1 250 / Class 248**: ein echter Grandmaster im Netz gewinnt.
- Erscheint ein besserer Master, wird das Programm **passiv** und sendet nicht mehr (BMCA).
- Das Senden endet, wenn das Mithören stoppt oder das Programm geschlossen wird.

> **Nur für Tests und Labor.** Software-Zeitstempel lassen die Uhr um Hunderte Mikrosekunden schwanken. Nicht im Live-Netz verwenden. Dante-Geräte nutzen standardmäßig PTPv1 und folgen diesem Modus nur mit aktiviertem AES67-Modus.


## Aktualisierung {#guncelleme}

Beim Start prüft das Programm einmal im Internet, ob es eine neue Version gibt. Ohne Internet wird nichts angezeigt.

- Gibt es eine neue Version, erscheint im Kopfbereich statt "by Kamil Özgen · Technoscope" ein gelber Link: **Neue Version vX.Y verfügbar · Aktualisieren**.
- Nach einem Klick fragt das Programm nach. Mit **Ja** lädt es die neue Version in denselben Ordner, startet sie und löscht die alte exe.
- Das Programm installiert nie etwas von selbst. Ohne Klick ändert sich nichts.
- Läuft das Mithören oder der Master-Modus, zuerst stoppen.
- Ihre Einstellungen bleiben erhalten.
- Liegt das Programm in einem Ordner ohne Schreibrecht, öffnet sich die Release-Seite im Browser; dort die neue Zip-Datei laden.
- Zeigt eine Desktop-Verknüpfung auf die alte exe, die Verknüpfung für die neue exe neu anlegen (der Dateiname enthält die Version).
## Fehlersuche {#sorunlar}

- **Keine Nachrichten:** Richtige Karte gewählt? Bei IGMP-Snooping: ist ein Querier aktiv? Liegt PTP in einem anderen VLAN? Wurde die Firewall-Regel angelegt (als Administrator starten)?
- **Port belegt:** Bei laufendem Dante Controller / DVS das Kästchen ankreuzen. Das Programm schreibt den Namen der belegenden Anwendung ins Protokoll.
- **Nur Clients sichtbar:** Der Master liegt evtl. in einem anderen VLAN oder der Switch leitet Announce/Sync nicht an diesen Port weiter.
- **Große Abweichung:** Eventuell geht die Uhr dieses Computers falsch, nicht der Grandmaster. Nur zum Vergleich.
- Für Fragen und Feedback den Link **Kontakt** im Programm nutzen.
