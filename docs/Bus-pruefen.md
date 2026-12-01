# Heizungsbus erstmals prüfen

> **Vor dem Anschließen die Stationsadresse prüfen.** Die Standard-Busadresse des Routers ist **21** (hexadezimal). Jeder Teilnehmer benötigt eine eindeutige Adresse. Kein zweiter Router und keine Raumstation darf dieselbe Adresse verwenden.

| Gerät / Beispielkonfiguration | Busadresse (hexadezimal) |
| --- | --- |
| Zentralregler TopTronic 233B | 10 |
| RS-10, Kennzahl 02 / Mischerkreis 2 | 22 |
| Router, Kennzahl 01 / Mischerkreis 1 | 21 |

1. Unter **Einstellungen → Anlagenkonfiguration** Heizkreise, tatsächliche Raumstationen und Router-Bus-ID passend zur eigenen Anlage prüfen. Keine doppelte Stationsadresse zulassen [3].

2. Bisherigen Testadapter oder bisherigen Router vom Bus trennen. Bei ausgeschalteten Geräten das RS485-Modul nach Seiten 2-3 anschließen.

3. Einschalten und zunächst **nur Empfang und Anzeige prüfen**: Übersicht öffnen, auf aktuelle Werte achten und im **Serial Log** Empfangszähler und Fehler beobachten.

4. Temperaturen und Zustände mit der realen Anlage vergleichen. Ein UART-Gerät allein beweist noch keine korrekt angeschlossene Busleitung.

5. Erst nach plausibler Anzeige eine einzelne, bewusst gewählte Sollwertänderung testen und die Rückmeldung des Reglers abwarten. Keine wiederholten Klicks während eines laufenden Auftrags.

## Buskommunikation

Die Firmware enthält UART1-Unterstützung und den Busdienst. Der Router nimmt mit der eingestellten Stationsadresse aktiv am Bus teil. Die Prüfung von Empfang, angezeigten Werten und Schreibfunktion gehört deshalb zur Inbetriebnahme jeder Anlage.

Eine erfolgreiche Netzwerkeinrichtung bestätigt noch keine funktionsfähige Heizungsanbindung. Den Anschluss erst nach erfolgreicher Prüfung der Buskommunikation als betriebsbereit bewerten.

[Projektstartseite](../README.md) · [Installationsübersicht](Home.md)
