# RS485-Modul und Heizungsbus

![Abb. 2: TTL-RS485-Modul mit angeschlossenen Bus- und UART-Leitungen.](bilder/rs485-modul-anschluesse.jpg)

| RS485-Modul | Heizung / Busanschluss |
| --- | --- |
| GND | GND |
| A / A+ | A |
| B / B- | B |

**Das RS485-Modul mit dem Heizungsbus verbinden: GND an GND, A an A und B an B.** Maßgeblich sind die Anschlussbezeichnungen, nicht die Leitungsfarben. **+UB der Raumstation nicht mit VCC des Moduls verbinden.**

Die Lage und Nummerierung der Reglerklemmen dem anlagenspezifischen Anschlussplan entnehmen. Die RS-10-Anleitung unterscheidet die Datenleitungen A/B und die Versorgung +UB/GND [3].

> **Arbeiten am geöffneten Heizungsregler gehören in fachkundige Hände.** Nur den vorgesehenen Kleinspannungs-Datenbus verwenden. Die Heizungsnetzspannung und Busversorgung gehören nicht an die UART-Pins.

**Busabschluss:** Die 120-Ohm-Lötbrücke am Modul bleibt bei der hier beschriebenen Anschlussvariante offen. Vor Änderungen an Leitungsführung oder Abschlusswiderständen die Terminierung des gesamten Busses prüfen.

**Versorgung und Logikpegel:** Der originale MAX485 ist für 5 V spezifiziert [4]. Der gezeigte 3,3-V-Anschluss gilt ausschließlich für das angegebene, in dieser Konfiguration erprobte Modul. Andere Module vor Verwendung auf Versorgungsspannung und UART-Pegel prüfen. Am Mango sind keine 5-V-UART-Pegel zulässig.

[Projektstartseite](../README.md) · [Installationsübersicht](Home.md)
