# Heim-NAS mit OpenMediaVault & WireGuard-VPN

Selbst geplantes und eingerichtetes NAS auf Basis eines gebrauchten Lenovo ThinkCentre M710s mit OpenMediaVault. Der Zugriff von außen läuft über ein WireGuard-VPN auf der FRITZ!Box.

---

## Ziel des Projekts

- Zentraler Speicherort für Dateien im Heimnetz
- Sicherer Zugriff von unterwegs
- Praktische Erfahrung 

## Hardware

| Komponente | Details |
|---|---|
| Gerät | Lenovo ThinkCentre M710s 
| CPU | Intel Core i5-7400 
| RAM | 16 GB DDR4 
| Systemlaufwerk | 256 GB SSD 
| Datenlaufwerke | 3x HDDs
| Netzwerk | 1 Gb/s, per LAN an der FRITZ!Box 

## Software

| Bereich | Lösung |
|---|---|
| Betriebssystem | OpenMediaVault 8.8.4-1|
| Dateisystem | EXT4 |
| Redundanz | nope
| Freigaben | SMB/CIFS |
| Fernzugriff | WireGuard-VPN über die FRITZ!Box |
| Container | Docker |

## Netzwerkübersicht

```
 Internet
    │
 ┌──┴───────────────┐
 │ FRITZ!Box        │  WireGuard-VPN-Server
 │ 192.168.178.1    │
 └──┬───────────────┘
    │ LAN
    ├── NAS (OMV)     192.168.178.xx  (feste IP)
    ├── PC / Laptop
    └── ...
 VPN-Clients (Handy, Laptop) ──► Tunnel zur FRITZ!Box ──► NAS im Heimnetz
```

## Dokumentation

| Schritt | Datei |
|---|---|
| 1. Planung & Hardwareauswahl | 
| 2. Installation von OpenMediaVault | 
| 3. Festplatten, Dateisystem, RAID | 
| 4. Benutzer, Rechte & SMB-Freigaben | 
| 5. WireGuard-VPN über die FRITZ!Box | 
| 6. Backup & Wartung | 
| 7. Probleme & Lösungen | 
| 8. Docker & Jellyfin |

## Entscheidungen 

- **Warum OpenMediaVault?**  Kostenlos, verträgt sich gut mit alter Hardware und ich wollte Erfahrungen mit Linux sammeln.
- **Warum WireGuard?** Open Source, schnell, einfache Einrichtung, direkt in der FRITZ!Box integriert.
- **Warum Docker?** Dienste wie Jellyfin laufen abgeschottet vom Grundsystem, lassen sich einfach aktualisieren und wieder entfernen, ohne OMV zu beeinflussen.

## Was ich gelernt habe

- Linux-Server über Weboberfläche und SSH verwalten
- Unterschied RAID vs. Backup (muss aber noch Eingerichtet werden da Speicher teuer ist)
- Feste IP-Adressen / DHCP-Reservierung, Subnetze
- Benutzer- und Rechtekonzept für Freigaben
- VPN-Grundlagen

## Geplante Erweiterungen

- [ ] Automatisches Backup auf externe Platte
- [x] E-Mail-Benachrichtigung bei SMART-Fehlern
- [x] Docker eingerichtet, Jellyfin als Mediaserver
- [ ] Weitere Container 
- [ ] USV 

---
