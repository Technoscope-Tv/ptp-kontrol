# Technoscope PTP Monitor · User manual {#baslangic}

Windows 10 / 11 · by Kamil Özgen · Technoscope

![Main window](../ekran/ptp-en-acik.png)

## What is it for? {#ne}

This program listens to the **PTP (IEEE 1588)** clocks on the network: which device is grandmaster, how many masters there are, which domain and profile are used, and whether messages arrive regularly. It was made for quick troubleshooting on SMPTE ST 2110, AES67 and Dante networks.

The program **only listens**. Nothing is sent to the network unless you turn on Master mode. No installation needed.

> This is a troubleshooting tool, not a measuring instrument. It uses Windows software timestamps, so it cannot measure offset at nanosecond level. The "Approx. offset" and "Jitter" columns give an idea at millisecond level.

## Quick start {#hizli}

1. Download and unzip, double-click the exe. Click **Yes** for administrator rights (firewall rule for UDP 319/320).
2. Choose the card connected to the PTP network in **Network card**.
3. If Dante Controller or Dante Virtual Soundcard is running on this PC, tick **"Dante Controller … running"**.
4. Click **Start listening**. The grandmaster and devices appear within a few seconds.

> If Windows shows "unknown publisher": **More info → Run anyway**.

## Network card {#kart}

- All wired and Wi-Fi cards are listed with their IP addresses. VLANs that appear as separate virtual adapters in Windows can be selected too.
- On the selected card the program joins 224.0.1.129 (PTP), 224.0.1.130–132 (PTPv1 subdomains) and 224.0.0.107 (peer-to-peer).
- IP, mask and MAC address are shown below the card.

## Dante and port sharing {#dante}

PTP uses UDP ports 319 and 320. Dante Controller and Dante Virtual Soundcard open these ports too.

- **Box ticked:** ports are opened shared; the program works alongside the Dante software.
- **Box not ticked:** ports are opened exclusively. If another program uses them, the program names it and suggests ticking the box.
- If the ports cannot be opened even in shared mode, another program holds them exclusively; close that program.

## Summary and table {#tablo}

The **summary box** shows the best master per domain according to BMCA: likely profile, grandmaster identity and manufacturer, Priority 1/2, clock class, accuracy, time source, Sync and Announce rate, one-/two-step and number of clients.

**Table columns:**

| Column | Meaning |
|---|---|
| Role | Master (sends Announce), Client (sends Delay_Req / Pdelay), This PC (master mode) |
| Domain | PTPv2 domain number or PTPv1 subdomain (e.g. `_DFLT`) |
| Clock ID / Manufacturer | Clock identity; manufacturer if derived from a MAC address |
| P1/P2, Class, Accuracy | Grandmaster data from the Announce message |
| Sync/s, Ann./s | Messages per second (Delay_Req rate for clients) |
| Approx. offset | Approximate difference between PTP time and this computer's clock. `1970`: grandmaster not set to real time |
| Jitter | Spread of Sync arrival intervals |

- **Green row:** best master of the domain.
- **Red row:** conflicting or silent master.
- **Export to Excel** saves the table as a coloured `.xlsx`; **Clear list** resets the counters.

The likely profile is guessed from domain and message intervals: domain 127 + 4 Announce/s → SMPTE ST 2059-2; domain 0 + 8 Sync/s → AES67 / Dante PTPv2; PTPv1 → Dante default.

## Warnings {#uyarilar}

- **More than one grandmaster:** different grandmasters announce in the same domain. Normally the loser goes passive; if not, a domain/profile setting is wrong.
- **No announce from the master:** no message for 3 Announce intervals (cable, switch, IGMP or GM failure).
- **Clock class:** 248 free-running (no reference), 7/14 holdover, 52/58/187/193 degraded.
- **Sync sparse:** fewer than half the expected Sync messages; possible packet loss or IGMP issue.
- **PTP time 1970:** the grandmaster is not tied to real time. Fine for sync; connect the GM to GPS/NTP for timestamps.
- **Several domains / PTPv1 + PTPv2:** for information; with Dante AES67 mode both appear.

## Master (simulator) mode {#master}

Turns the computer into a temporary PTPv2 grandmaster when there is no grandmaster on site yet: it sends Announce, Sync and Follow_Up and answers Delay_Req with Delay_Resp.

1. Start listening first.
2. Choose profile (AES67, ST 2059-2, IEEE 1588 default), domain, Priority 1/2 and class.
3. Click **Start master** and confirm the warning.

- Default **P1 250 / class 248**: a real grandmaster on the network wins.
- If a better master appears, the program goes **passive** and stops broadcasting (BMCA).
- Broadcasting stops when listening stops or the program closes.

> **For tests and labs only.** Software timestamps can make the clock wander by hundreds of microseconds. Do not use on a live production network. Dante devices use PTPv1 by default and follow this mode only with AES67 mode enabled.


## Updates {#guncelleme}

When it starts, the program checks once on the internet whether a new version exists. Without internet it shows nothing.

- If there is a new version, a yellow link replaces "by Kamil Özgen · Technoscope" in the header: **New version vX.Y available · Update**.
- Click it and the program asks first. If you click **Yes**, it downloads the new version into the same folder, starts it and deletes the old exe.
- The program never installs anything by itself. Nothing changes until you click.
- If listening or Master mode is on, stop it first.
- Your settings are kept.
- If the program is in a folder it cannot write to, the release page opens in your browser; download the new zip there.
- If a desktop shortcut points to the old exe, create it again for the new exe (the file name contains the version).
## Troubleshooting {#sorunlar}

- **No messages:** right card selected? If the switch uses IGMP snooping, is a querier active? Is PTP on another VLAN? Was the firewall rule added (run as administrator)?
- **Port busy:** tick the box if Dante Controller / DVS is running. The program writes the name of the application holding the port to the log.
- **Only clients visible:** the master may be on another VLAN or the switch does not forward Announce/Sync to this port.
- **Large approx. offset:** this computer's clock may be wrong rather than the PTP grandmaster. For comparison only.
- For questions and feedback use the **Contact** link in the program.
