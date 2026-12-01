# Drittanbieter und Lizenzhinweise

## Umfang

Dieses Repository stellt die Projektbeschreibung, Installationsdokumentation, Hardwarefotos, Bildschirmaufnahmen und eine animierte Bedienfolge bereit. Es enthält derzeit keine Router-Firmware, ausführbaren Heizungsprogramme oder ausgelesenen Regler-ROMs.

Die folgenden Angaben unterscheiden Komponenten der Heizungssoftware von ihrem OpenWrt-Unterbau. Die jeweiligen Original-Lizenzen bleiben unabhängig vom Copyright eigener Projektbeiträge gültig.

## QR-Code-Generator: Project Nayuki

Die QR-Code-Funktion der Heizungssoftware enthält angepasste Routinen aus dem QR Code generator von **Project Nayuki**.

- Copyright (c) Project Nayuki.
- Lizenz: MIT.
- Projekt: https://github.com/nayuki/QR-Code-generator
- Projektseite: https://www.nayuki.io/page/qr-code-generator-library
- Vollständiger Lizenztext: [Nayuki-QR-MIT.txt](LICENSES/Nayuki-QR-MIT.txt).

Der Copyright- und Lizenzhinweis ist außerdem im Kopf der Programmdatei `qr.js` und in der danebenliegenden Lizenzdatei enthalten. Anpassungen betreffen die Einbindung in die Heizungsoberfläche. Die MIT-Rechte an den betreffenden Fremdanteilen werden durch die Projektbedingungen nicht eingeschränkt.

## LuCI / OpenWrt-Weboberfläche

Die Heizungsoberfläche verwendet LuCI auf OpenWrt. LuCI ist auch in den Bildschirmaufnahmen sichtbar.

- Projekt: https://github.com/openwrt/luci
- Grundlegende LuCI-Lizenz: Apache License 2.0; einzelne Komponenten können abweichend lizenziert sein.
- Vollständiger Lizenztext: [LuCI-Apache-2.0.txt](LICENSES/LuCI-Apache-2.0.txt).
- Urheberhinweise: [LuCI-NOTICE.txt](LICENSES/LuCI-NOTICE.txt).

Die Lizenzdateien dokumentieren LuCI als technische Grundlage. LuCI-Programmdateien werden mit diesem Dokumentationsrepository nicht ausgeliefert.

## OpenWrt und weitere Systemkomponenten

OpenWrt ist die Betriebssystemgrundlage des Routers und umfasst eigenständig lizenzierte Pakete. Dazu gehören unter anderem Linux und BusyBox sowie Netzwerkdienste, Bibliotheken und Python. Die Lizenzen unterscheiden sich je Paket, beispielsweise GPL, LGPL, MIT, ISC, BSD, Apache und Python-Lizenzen.

- OpenWrt-Projekt: https://github.com/openwrt/openwrt
- Grundlegender Hinweis: [OpenWrt-COPYING.txt](LICENSES/OpenWrt-COPYING.txt).
- GNU General Public License Version 2: [GPL-2.0.txt](LICENSES/GPL-2.0.txt).

Diese Hinweise sind keine pauschale Lizenz für alle Firmware-Bestandteile. Für ein Firmware-Release sind die Paketversionen, ihre Lizenztexte und die jeweils erforderlichen korrespondierenden Quelltexte einschließlich Build-Unterlagen dem konkreten Release zuzuordnen. Ein Link auf eine allgemeine Projektstartseite ersetzt kein solches Quelltextpaket. Dieses Repository bietet derzeit keinen Firmware-Download an.

## Dokumentation und Abbildungen

Hardwarefotos, Screenshots und die daraus erstellte GIF-Bedienfolge zeigen den beschriebenen Aufbau und die Heizungsoberfläche. Die GIF-Datei ist eine animierte Folge vorhandener Bildschirmaufnahmen. Herstellerunterlagen sind als externe Referenzen verlinkt; Regler-Firmware und Handbücher anderer Hersteller werden nicht als Download mitgeliefert.

Die PDF verwendet eingebettete Teilmengen der Windows-Schrift Segoe UI. Die Schrift gehört Microsoft und wird nicht als separate Schriftdatei oder Webfont angeboten. Informationen zur Dokumenteinbettung: [Microsoft Font redistribution FAQ](https://learn.microsoft.com/en-us/typography/fonts/font-faq#document-embedding).

## Marken und Produktverweise

Hoval, TopTronic, GL.iNet, OpenWrt und andere Produktbezeichnungen dienen der Identifikation der kompatiblen Geräte und verwendeten Komponenten. Rechte der jeweiligen Inhaber bleiben unberührt. Es besteht keine Herstellerfreigabe oder Herstellerpartnerschaft durch die Nennung dieser Bezeichnungen.

Die Amazon-Links sind direkte Produktverweise ohne Affiliate-Kennung. Produktangebot, Lieferumfang und Verfügbarkeit werden vom Händler bestimmt.

[Projektstartseite](README.md) · [Copyright und Nutzungsrechte](COPYRIGHT.md)
