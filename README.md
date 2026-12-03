# Technoscope PTP Monitor

**Ağdaki PTP saatlerini izler · ST 2110, AES67, Dante** · *Monitors the PTP clocks on the network* · *Überwacht die PTP-Uhren im Netz*

by **Kamil Özgen · Technoscope**

🇹🇷 [Türkçe](#türkçe) · 🇬🇧 [English](#english) · 🇩🇪 [Deutsch](#deutsch)

<img src="ekran/ptp-tr-acik.png" alt="Technoscope PTP Monitor" width="640">

---

## Türkçe

Ağdaki PTP (IEEE 1588) trafiğini dinler: hangi cihaz grandmaster, kaç master var, hangi domain ve profil kullanılıyor, mesajlar düzenli mi. SMPTE ST 2110, AES67 ve Dante ağlarında sahada hızlı teşhis için yapıldı.

### Özellikler
- **Ağ kartı seçimi:** bütün kablolu ve Wi-Fi kartlar IP adresleriyle listelenir; VLAN adaptörleri de seçilebilir.
- **PTPv2 ve PTPv1:** 224.0.1.129 (ve PTPv1 alt alanları, P2P) üzerinden UDP 319/320 dinlenir; tüm domain'ler yakalanır. Dante'nin PTPv1 trafiği de çözülür.
- **Canlı tablo:** Clock ID ve üretici, Priority 1/2, Clock Class, Accuracy, Sync ve Announce hızı, yaklaşık saat farkı ve jitter. BMCA'ya göre en iyi master yeşil, çakışan master kırmızı.
- **Uyarılar:** birden fazla grandmaster, susan master, holdover / serbest çalışma, seyrek Sync, 1970 tabanlı PTP zamanı, birden fazla domain.
- **Dante ile birlikte:** "Dante Controller açık" kutusu portları paylaşımlı açar; port meşgulse portu kullanan program adıyla gösterilir.
- **PTP Master (simülatör):** test ve lab için bilgisayarı geçici PTPv2 grandmaster yapar (AES67 / ST 2059-2 / varsayılan profil). Varsayılan P1 250 / class 248; daha iyi bir master görülürse kendiliğinden pasife geçer.
- **Excel'e aktarma**, olay günlüğü, **kullanım kılavuzu** (**?** ya da **F1**, internetsiz) · [Türkçe](kilavuz/tr.md) · [English](kilavuz/en.md) · [Deutsch](kilavuz/de.md)
- **Türkçe, English, Deutsch** · koyu / açık tema

### İndirme ve kullanım
1. [**Releases**](https://github.com/Technoscope-Tv/ptp-monitor/releases/latest) sayfasından son sürümün zip dosyasını indirin, açın, exe'ye çift tıklayın.
2. Yönetici izni ister (UDP 319/320 güvenlik duvarı kuralı için); **Evet**'e tıklayın.
3. Ağ kartını seçin, gerekiyorsa Dante kutucuğunu işaretleyin, **Dinlemeyi başlat**'a basın.

Kurulum gerekmez. Windows 10 ve 11'de çalışır. Program imzasız olduğu için Windows "bilinmeyen yayıncı" uyarısı verebilir: **Ek bilgi → Yine de çalıştır**.

> **Not:** Bu bir teşhis aracıdır, ölçüm cihazı değildir. Windows yazılım zaman damgası kullandığı için offset nanosaniye seviyesinde ölçülemez; master modu canlı yayın için değil, test ve lab içindir.

---

## English

Listens to the PTP (IEEE 1588) traffic on the network: which device is grandmaster, how many masters there are, which domain and profile are used and whether messages arrive regularly. Made for quick troubleshooting on SMPTE ST 2110, AES67 and Dante networks.

### Features
- **Network card selection** with IP addresses; VLAN adapters can be selected too
- **PTPv2 and PTPv1** on 224.0.1.129 (plus PTPv1 subdomains and P2P), UDP 319/320, all domains; Dante PTPv1 is decoded
- **Live table:** clock ID and manufacturer, Priority 1/2, clock class, accuracy, Sync and Announce rate, approximate offset and jitter; best master (BMCA) in green, conflicting masters in red
- **Warnings:** multiple grandmasters, silent master, holdover / free-running, sparse Sync, 1970-based PTP time, several domains
- **Works with Dante:** the "Dante Controller running" box opens the ports shared; if a port is busy, the program holding it is named
- **PTP master (simulator)** for tests and labs: temporary PTPv2 grandmaster (AES67 / ST 2059-2 / default). Default P1 250 / class 248; goes passive automatically when a better master appears
- **Export to Excel**, event log, **user manual** (**?** or **F1**, offline) · [English](kilavuz/en.md)
- **Türkçe, English, Deutsch** · dark / light theme

Download the zip from [**Releases**](https://github.com/Technoscope-Tv/ptp-monitor/releases/latest), unzip, run the exe and click **Yes** for administrator rights. No installation needed. Windows 10/11.

> **Note:** A troubleshooting tool, not a measuring instrument: software timestamps cannot measure offset at nanosecond level, and master mode is for tests and labs, not live production.

---

## Deutsch

Hört den PTP-Verkehr (IEEE 1588) im Netz mit: welches Gerät Grandmaster ist, wie viele Master es gibt, welche Domain und welches Profil genutzt werden und ob die Nachrichten regelmäßig ankommen. Für die schnelle Fehlersuche in SMPTE-ST-2110-, AES67- und Dante-Netzen.

### Funktionen
- **Netzwerkkarte** mit IP-Adressen wählbar, auch VLAN-Adapter
- **PTPv2 und PTPv1** auf 224.0.1.129 (plus PTPv1-Subdomains und P2P), UDP 319/320, alle Domains; Dante-PTPv1 wird dekodiert
- **Live-Tabelle:** Clock ID und Hersteller, Priority 1/2, Clock Class, Genauigkeit, Sync- und Announce-Rate, ungefähre Abweichung und Jitter; bester Master (BMCA) grün, konkurrierende Master rot
- **Warnungen:** mehrere Grandmaster, stummer Master, Holdover / freilaufend, zu seltene Sync, PTP-Zeit ab 1970, mehrere Domains
- **Neben Dante:** Das Kästchen „Dante Controller läuft“ öffnet die Ports geteilt; ist ein Port belegt, wird das belegende Programm genannt
- **PTP-Master (Simulator)** für Tests und Labor: vorübergehender PTPv2-Grandmaster (AES67 / ST 2059-2 / Standard). Standard P1 250 / Class 248; wird automatisch passiv, wenn ein besserer Master erscheint
- **Excel-Export**, Ereignisprotokoll, **Handbuch** (**?** oder **F1**, offline) · [Deutsch](kilavuz/de.md)
- **Türkçe, English, Deutsch** · dunkles / helles Design

Zip unter [**Releases**](https://github.com/Technoscope-Tv/ptp-monitor/releases/latest) herunterladen, entpacken, exe starten und Administratorrechte mit **Ja** bestätigen. Keine Installation. Windows 10/11.

> **Hinweis:** Ein Diagnosewerkzeug, kein Messgerät: Software-Zeitstempel erlauben keine Offset-Messung im Nanosekundenbereich, und der Master-Modus ist für Tests und Labor, nicht für den Live-Betrieb.

---

MIT License · © 2026 Kamil Özgen · Technoscope
