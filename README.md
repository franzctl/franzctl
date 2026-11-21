# Franz Schkommodau

Ich mache eine Umschulung zum **Fachinformatiker für Systemintegration** am BfW Dresden, Abschluss Januar 2028. Mein Fundament sind Linux, Netzwerk und Virtualisierung, Automatisierung ist mein Hebel, defensive Security meine Haltung.

Ich suche ein **Praktikum mit Perspektive auf Übernahme** im Raum Dresden: Systemintegration, IT-Betrieb oder Infrastruktur, langfristig in Richtung DevOps und Security.

Mehr über mich, mit Netzplan der Lernfirma: **[franzctl.github.io](https://franzctl.github.io)**

## Projekte

- **[Kernel für das Huawei MateBook E 2022](https://github.com/franzctl/matebook-e-2022-kernel):** Unter neueren Kerneln scheiterte die Bildausgabe des Tablets (Regression im Intel-Grafiktreiber i915 beim Dual-Link-DSI-Panel). Ursache eingegrenzt, den letzten funktionierenden Kernel 6.1.4 selbst gebaut und als RPM paketiert, dazu eine Installationsanleitung für Kollegen mit demselben Gerät.
- **[Website mit automatischem Rollout](https://github.com/franzctl/franzctl.github.io):** Statische Seite ohne Framework, bei jedem Push per GitHub Actions geprüft und ausgerollt. Die Actions sind auf Commit-Hashes festgelegt, jeder Job bekommt nur die Rechte, die er braucht.
- **Interne PKI mit step-ca:** Konzept und Testaufbau eines Zertifikatsservers für die Lernfirma, damit interne Dienste ohne Zertifikatswarnungen laufen. Traefik als Reverse Proxy, EAP-TLS-Demo über RADIUS, Projekt- und Kundendokumentation nach IHK-Vorgaben.
- **IT-Rechner:** Java-Anwendung mit Android-App für Subnetting, Umrechnungen und ein Nachschlagewerk zu Adressbereichen, Ports und VLANs. Als Schulprojekt entstanden und seitdem weiterentwickelt, inklusive erster JUnit-Tests.
- **IK-Rechner** *(in Arbeit)*: Rechner für Industriekaufleute auf Wunsch eines Mitumschülers. Kalkulationsschemata als Vorlagen zum Ausfüllen, ein gemeinsamer Kern für Desktop und Android.

## In der Lernfirma

In unserer Lernfirma (simuliertes Unternehmen) betreue ich im Team die Infrastruktur:

- OPNsense-Firewall als HA-Paar und ein WireGuard-Tunnel, der einen Ausweichraum über OpenWrt ans Hauptnetz anbindet
- Proxmox-Cluster mit zwei Knoten und Proxmox Backup Server
- Samba-Fileserver als schlanker LXC-Container statt einer TrueNAS-VM, Rechte über POSIX-ACLs, produktiv seit August 2026
- Wiki mit BookStack in Docker

## Werkzeuge

Debian · Fedora · Proxmox VE · LXC · Docker · OPNsense · WireGuard · OpenWrt · step-ca · Traefik · Samba · Bash · Python · Java · Android · Git · GitHub Actions

**Als Nächstes:** eigenes Homelab auf Proxmox, Ansible, Kotlin
