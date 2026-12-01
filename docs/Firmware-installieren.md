# Firmware über den Bootloader

1. Mango vom Strom trennen. Nur PC-LAN und Stromversorgung verwenden; andere Netzwerkanschlüsse bleiben zunächst frei.

2. Reset-Taste gedrückt halten, Strom anschließen und die veränderte LED-Blinkfolge abwarten. Beim GL-MT300N-V2 nennt GL.iNet fünf Blinkzeichen; danach loslassen. Details können je Bootloader variieren [1].

3. Im Browser **http://192.168.1.1** öffnen. Die Bootloader-Seite muss **Firmware Update** anzeigen.

> **Datei auswählen → passende .bin auswählen → Update firmware.**
> 
> Die konkrete Beschriftung kann je Bootloader etwas abweichen. Nicht die ZIP oder die Einstellungssicherung auswählen.

4. Upload und Schreibvorgang vollständig abwarten. Der Router startet anschließend automatisch neu. Auch wenn vorübergehend keine Rückmeldung erscheint, den Vorgang abwarten.

> [!WARNING]
> **Installation und Neustart können bis zu 15 Minuten dauern.**
>
> **Stromversorgung und Kabel nicht trennen. Keinen Reset auslösen!** Ein Abbruch kann die Firmware beschädigen und dazu führen, dass der Router nicht mehr startet.

5. Den Ethernet-Adapter des PCs wieder auf **Automatisch (DHCP)** und automatische DNS-Zuweisung stellen. Bei Bedarf LAN-Kabel kurz neu verbinden.

6. Nach dem Neustart **http://192.168.8.1** öffnen. Der PC sollte eine Adresse im Bereich **192.168.8.100-199** erhalten.

## Zwei Adressen, zwei Betriebszustände

| Adresse | Bedeutung |
| --- | --- |
| 192.168.1.1 | Bootloader für Wiederherstellung und Firmware-Upload. |
| 192.168.8.1 | Heizungssoftware im Normalbetrieb über LAN oder Notfall-WLAN. |

Das vollständige Firmwarepartitions-Abbild über die hier beschriebene Bootloader-Seite installieren. Nicht ohne Prüfung über LuCI „Firmware aktualisieren“ einspielen. Ein Reset auf OpenWrt-Werkseinstellungen kann installierte Programme und Einstellungen entfernen.

[Projektstartseite](../README.md) · [Installationsübersicht](Home.md)
