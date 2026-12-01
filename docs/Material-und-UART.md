# Material und UART-Anschluss

Benötigt werden ein **[GL.iNet Mango GL-MT300N-V2 (Amazon)](https://www.amazon.de/dp/B073TSK26W)**, ein geeignetes USB-Netzteil, LAN-Kabel, isolierte Anschlussleitungen und das nachfolgend aufgeführte TTL-RS485-Modul. Für Protokolle ist ein USB-Stick optional.

| Bauteil | Ausführung / Anschluss |
| --- | --- |
| RS485-Modul | Eltichorix TTL auf RS485 UART Modul 3,3 V/5 V; [Amazon: B0HBF86KS9 (Produkt öffnen)](https://www.amazon.de/dp/B0HBF86KS9). Automatische Richtungsumschaltung, kein separater DE/RE-Anschluss. |
| Serieller Anschluss | UART1, **/dev/ttyS1**, TX1 GPIO45 / RX1 GPIO46. Kein USB-RS485-Adapter im Betriebspfad. |

| Mango UART1 | TTL-RS485-Modul |
| --- | --- |
| 3,3 V | VCC |
| GND | GND |
| TX1 / GPIO45 | TXD |
| RX1 / GPIO46 | RXD |

![Abb. 1: UART-Anschlüsse auf der Mango-Platine. Verwendet wird UART1 mit TX1 und RX1.](bilder/mango-uart-platine.jpg)

> **Anschluss des angegebenen Moduls: TX1 an TXD und RX1 an RXD.** Die Anschlussbezeichnungen des Moduls beziehen sich auf den Controller. TX und RX bei diesem Modul nicht kreuzen.

Die Zeichnung zeigt elektrische Zuordnungen, nicht die räumliche Reihenfolge der Lötpads. Pads anhand der Platinenbeschriftung und des GL.iNet-Pinouts identifizieren [2]. UART0 ist die Systemkonsole und wird hier nicht verwendet.

## Vor dem Einschalten

Router und angeschlossene Baugruppen zum Verdrahten stromlos machen. Leitungen isolieren, Zugentlastung vorsehen und Kurzschlüsse ausschließen. Keine 5-V-Logiksignale direkt auf den 3,3-V-UART des Mango geben.

**Versorgung:** Das Schema zeigt den Anschluss des angegebenen Moduls mit 3,3 V. Die Hinweise zu Versorgung und Logikpegeln auf Seite 3 beachten.

[Projektstartseite](../README.md) · [Installationsübersicht](Home.md)
