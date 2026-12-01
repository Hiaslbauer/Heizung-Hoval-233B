# Notfallzugang und Fehlerhilfe

| Symptom | Prüfen / Vorgehen |
| --- | --- |
| 192.168.8.1 nicht erreichbar | PC am LAN-Port? Ethernet wieder auf automatisch/DHCP? Erhaltene Adresse 192.168.8.100-199? Bei WLAN-Verbindung das Notfall-WLAN wählen. |
| Nach Flashen weiterhin 192.168.1.1 gesucht | 192.168.1.1 ist nur der Bootloader. Normalbetrieb über 192.168.8.1; PC von der festen Flash-IP wieder auf DHCP stellen. |
| Notfall-WLAN nicht sofort sichtbar | Der Fallback startet verzögert: etwa 90 Sekunden Startwartezeit plus vier Prüfungen im Abstand von 30 Sekunden, zuzüglich Systemstart. LAN ist der direkte Rückweg. |
| Kein Heimnetz eingerichtet | Ohne gespeicherten aktiven WLAN-Uplink und ohne WAN-IP bleibt das eingeschaltete Notfall-WLAN an. |
| Ein eingerichtetes WLAN fällt aus | Fallback kann den WLAN-Client vorübergehend abschalten. Ohne verbundene Notfall-WLAN-Clients wird ein tatsächlich eingerichteter Uplink nach zehn Minuten erneut versucht; dabei kann der AP kurz verschwinden. |
| WLAN-Passwort falsch | Fehlermeldung im Assistenten abwarten, über LAN oder Notfall-WLAN zurückkehren und Daten erneut eingeben. |
| Keine Heimnetz-IP am WAN | Kabel gehört an WAN, Gegenstelle muss DHCP anbieten. Vergebene IP im Heimrouter prüfen. LAN bleibt 192.168.8.1. |
| Daten veraltet / keine Heizungswerte | Bus noch getrennt? Modulversorgung, GND, TX1/RX1 und A/B prüfen lassen. Stationsadresse darf nicht doppelt belegt sein. |

Notfall-WLAN: **Heizung Admin Notfall** · Passwort **goodlife** · Browser **http://192.168.8.1**. Anmeldung an der Heizungsseite bleibt zusätzlich erforderlich.

Wenn ein Reset erwogen wird, zuerst eine Sicherung anlegen. Ein allgemeiner OpenWrt-Werksreset ist kein Ersatz für die hier beschriebene Wiederherstellung.

[Projektstartseite](../README.md) · [Installationsübersicht](Home.md)
