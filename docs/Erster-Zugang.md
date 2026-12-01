# Erster Zugang und Anschlüsse

**Heimrouter → WAN am Mango** (DHCP).

**Notebook → LAN am Mango**: `192.168.8.1`, automatische Adressvergabe.

1. Notebook mit dem **LAN-Port** verbinden. Im normalen Betrieb am Notebook keine feste IP-Adresse eintragen.

2. **http://192.168.8.1** öffnen. Bei der ersten Anmeldung Benutzer **root** und Passwort **goodlife** eingeben. Wurde das Passwort bereits geändert, das eigene Passwort verwenden.

3. **Heizung → Einstellungen → Einrichtungsassistent starten** auswählen. Der Assistent ist für root vorgesehen.

![Abb. 3: Einstieg in den Einrichtungsassistenten auf der Einstellungsseite.](bilder/04-einstellungen-einstieg.jpg)

## Zugang über das Heimnetz

Das Kabel vom Heimrouter gehört an **WAN**. Der Mango bezieht dort automatisch eine Heimnetz-IP. Diese IP im Heimrouter nachsehen oder später im Assistenten ablesen. Für den Zugriff aus dem Heimnetz die vergebene Heimnetz-IP verwenden; **192.168.8.1** bleibt der direkte LAN-/Notfall-Zugang.

Der WAN-Port dient als **vertrauenswürdiger Heimnetzanschluss**. Routerdienste sind darüber erreichbar. Den Port mit dem Heimrouter verbinden; er ist nicht für einen direkten, ungeschützten Internetanschluss vorgesehen. Heimnetz und lokales LAN bleiben getrennte, geroutete Netze.

> Das angeschlossene Heimnetz darf nicht ebenfalls **192.168.8.0/24** verwenden. Bei einer solchen Überschneidung müssen die Netze zuerst getrennt adressiert werden.

[Projektstartseite](../README.md) · [Installationsübersicht](Home.md)
