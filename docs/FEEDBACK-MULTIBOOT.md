# MultiBoot: Rückmeldung und redaktionelle Entscheidungen

Stand: 07.12.2026. Bezug: Rückmeldung zur **VU+ Solo² mit dem neuen MultiBoot-Verfahren**, vom Auftraggeber bestätigt. Die genaue Imageversion des Nutzers wurde nicht genannt. Dies ist eine interne Arbeitsnotiz; die Anleitung steht unter `src/content/docs/{de,en}/wartung/multiboot.mdx`.

## Im Handbuch umgesetzt

| Rückmeldung | Umsetzung / technische Einordnung |
| --- | --- |
| Verwaltung vor Einrichtung nicht auffindbar | Ersteinrichtung vor die Verwaltung gestellt. Beide Verwaltungspfade, Expertenmodus und bedingte Menüanzeige erklärt. |
| Schnellen USB-Stick wählen | Zuverlässigkeit, kleine Dateizugriffe, USB-Anschluss und dauerhafte Verwendung erklärt; keine unbelegte Produkt- oder Mindestgeschwindigkeitsempfehlung. |
| Stick wird neu formatiert | Datenverlust vor der Schrittfolge und unmittelbar vor „Slots erstellen“ hervorgehoben. Der gesamte Datenträger wird neu partitioniert. |
| FAT32 für den gesamten Stick | Berichtigt: Im `UBISlotManager` kleine FAT32-Startpartition, große gemeinsame ext4-Partition und 512-MiB-Swap. Im internen Chkroot-Zweig betrifft `mkfs.vfat` dagegen `/dev/block/by-name/others`. Diese Wege dürfen nicht gleichgesetzt werden. |
| Höchstens 32 GB wegen FAT32 | Nicht übernommen. Weder der geprüfte USB-Dialog noch FAT32 begründen diese pauschale Grenze. Keine universelle Zusicherung, dass jede größere USB-Hardware auf jedem Receiver bootet. |
| Stick muss angeschlossen bleiben | Vor der Einrichtung erläutert; externe Images benötigen ihren Systemdatenträger auch beim Neustart. |
| Stickgröße geteilt durch Slots bestimmt Flashgröße | Berichtigt: USB-Slots verwenden `linuxrootfsN`-Verzeichnisse auf einer gemeinsamen ext4-Partition ohne hier erzeugte feste Quota. Kein garantierter Platz pro Slot. |
| Einstellungen auf keinen Fall sichern/wiederherstellen | Sicherung und Restore getrennt. Vorheriges Sicherheitsbackup erhalten; für den ersten Test sauber starten und provisorische/alte Einstellungen nicht automatisch übernehmen. Kein generelles Backup-Verbot. |
| Verwechslung mit openmultiboot | Integriertes Verfahren und separates Plugin unterschieden. Keine Empfehlung, eine laufende Plugin-Installation unkontrolliert zu entfernen. |
| Englischer Boottext unklar | Originaltext, deutsche Bedeutung, MENU-Zeitfenster und Abwarten erklärt. Frühe Imageauswahl vom laufenden E2-Manager getrennt. |
| Screenshot gewünscht | Als Zwischenstand klar gekennzeichnete, responsive Erklärungsskizze, keine behauptete Originalaufnahme. Echter Bootmitschnitt bleibt ein gesonderter Hardware-Schritt. |

## Quellabgleich

- Enigma2: `f8d0dd18cfb16f4fee552c3e9af94fc0070b5eac`, Arbeitsbaum vor Bearbeitung sauber. `data/menu.xml`: `chkroot_multiboot` unter Standby/Restart, `level="2"`, Voraussetzung `canchkroot`; Manager nur bei `canMultiBoot`.
- `Components/SystemInfo.py`: Erkennung von `hasUBIMB`, `HasChkrootMultiboot`, `canchkroot`; `.disableChkroot` kann das Einrichtungsangebot ausblenden.
- `Screens/MultiBootManager.py`: `ChkrootInit` wählt bei `hasUBIMB` den `UBISlotManager`, sonst `rootInit`. Geräteauswahl, destruktiver Start über Grün, FAT32/ext4/Swap, Slotzahl 1–20 mit Größenbegrenzung und gemeinsame UUID/rootsubdir aus dem Code gelesen. Keine zusätzliche Bestätigungsabfrage in `UBISlotManager.createSlots` vorausgesetzt. INFO kann leere Slots ausblenden.
- `Screens/FlashManager.py` und `po/de.po`: Clean/Restore-Auswahl und Originalbeschriftung „Sauber. Flashen und nichts wiederherstellen.“ geprüft.
- OE-Alliance-Core: `5eaaa2600c9b9f704ffbc87f34587a95d9ba4e1c`. `meta-brands/meta-vuplus/conf/machine/vusolo2.conf` enthält `ubimb chkrootmb`; `box-hardware.inc` und `enigma-info.bb` liefern `hasUBIMB`. Damit ist die Zuordnung des vom Nutzer genannten Beispiels zum USB-Zweig belegt.
- Derselbe Core enthält weiterhin eigene Rezepte für `openmultiboot` und `enigma2-plugin-extensions-openmultiboot`. Das Plugin ist kein Ersatzname des integrierten Managers.
- Der genaue Text und die Beobachtung des grauen Bootbildschirms stammen aus der Rückmeldung. Für diese Änderung wurde weder das Initramfs-Programm ausgeführt noch ein konkretes Timeout oder Tastenschema der frühen Auswahl behauptet.

## Separate Softwarevorschläge, noch nicht implementiert

1. **Menü verständlicher benennen:** „MultiBoot erstmals einrichten“ / „Set up MultiBoot for the first time“, mit Hilfetext über Bootsystem-Änderung und möglichen Datenverlust. Chkroot kann in der Hilfe zur Unterscheidung vom Kexec-Verfahren stehen. Änderung an E2-Menü, Übersetzungen und ggf. Dialogtexten separat umsetzen. Interne Schlüssel wie `chkroot_multiboot` bleiben erhalten. Die Dokumentation verwendet bis dahin die tatsächlich vorhandene Beschriftung.
2. **Boottext übersetzen:** Im frühen Boot-/Initramfs-Programm umsetzen, nicht nur in `po/de.po`. Zu klären sind dessen tatsächliche Implementierung, ein vor Auswahl eines Images zugänglicher Sprachwert und ein sinnvoller Fallback bei leerem oder defektem Slot. Unterschiedliche Sprachen in mehreren Images beachten. Keine erfundene Zusage, dass die Enigma2-Sprachauswahl das bereits steuert.
3. **Plugin-Angebot prüfen:** Verfügbarkeit von OpenMultiBoot abhängig von Modell und bestehender Installation bewerten; eine pauschale Entfernung könnte bestehende Nutzer betreffen. Mindestens eine klare Paketbeschreibung zur Abgrenzung erwägen. Keine Feed-, Paket- oder Receiveränderung in diesem Dokumentationsauftrag.
4. **Authentische Bildserie:** Passende Solo² mit neuem MultiBoot, genaue Imageversion und freigegebenen leeren Stick verwenden. Vorher Zustand festhalten; Einrichtungsdialoge, Zielauswahl und Abschluss erfassen. Frühes Bootbild per Foto oder HDMI-Mitschnitt aufnehmen, da E2/OpenWebif in dieser Phase noch nicht laufen. Keine Neuformatierung einer vorhandenen Testbox allein zum Nachstellen des Feedbacks.

## Review für den ersten Hardware-Durchlauf

Menüauffindbarkeit mit Expertenmodus, tatsächliche Datenträgerauswahl, Slotzahl, Abschluss/Neustart, sichtbare leere Slots, erstes Image in freiem USB-Slot und Start ohne Restore prüfen. MENU-Zeitfenster und Abwarten am frühen Bootbild verifizieren. Dauerhaft angeschlossenen USB-Datenträger und Rückweg ins interne Image dokumentieren. Unbekannte Wartezeiten oder nicht ausgeführte Flashvorgänge nicht als geprüft ausgeben.
