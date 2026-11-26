# Auftrag 1: Enumeration / Fingerprinting

## Aufgabenstellung & Zielsetzung

Im Rahmen des Auftrags «Enumeration / Fingerprinting» im Modul 182 sollen aktive Netzwerksysteme identifiziert, offene TCP- sowie UDP-Ports ermittelt und die darauf laufenden Dienste inklusive Versionsnummern und Betriebssystem analysiert werden. Anschliessend werden zwei gefundene Schwachstellen recherchiert, eine davon praktisch in einer isolierten Testumgebung ausgenutzt und geeignete Resilienz-Massnahmen zur Absicherung dokumentiert.

Formale Vorgaben des Auftrags:

• Liste mit gefundenen Systemen sowie offenen Ports und Dienst-Versionen in der Dokumentation
• Dokumentation von sowohl TCP- als auch UDP-Scans
• Recherche von zwei Exploits sowie praktische Durchführung von einem Exploit inkl. Resilienz-Massnahmen


1. Testumgebung & VMs erstellen
Als Erstes habe ich die benötigten virtuellen Maschinen (Angreifer-System und verwundbares Zielsystem) aufgesetzt und für die Netzwerkanalyse vorbereitet:

Rolle	VM-Name	Betriebssystem	Ressourcen	IP-Adresse & Netzwerk

Angreifer-VM |	M182-A1-Kali01 |	Kali Linux (User: lvu)|	2 CPU Cores, 2048 MiB RAM |	192.168.1.50 (Bridged)
Ziel-VM |	M182-A1-Metasploit01 |	Metasploitable 2 (Linux) | 2 CPU Cores, 2048 MiB RAM |	192.168.1.51 (Bridged)

Hinweis zur Netzwerkkonfiguration:
Da beide VMs über den Netzwerkmodus «Bridged» im lokalen Subnetz (192.168.1.0/24) betrieben werden, beziehen sie ihre IP-Adressen direkt über den lokalen Router. Bei einem Wechsel des physischen Netzwerks würden sich die zugewiesenen IP-Adressen entsprechend ändern.
