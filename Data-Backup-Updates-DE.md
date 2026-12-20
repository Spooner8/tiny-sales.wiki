[🇬🇧 English](Data-Backup-Updates) · 🇩🇪 Deutsch

# Daten, Backup und Updates

All das finden Sie unter **Einstellungen → Daten** (und **System** für Updates).

## Backup und Wiederherstellen

![Einstellungen: Daten](images/settings-data.png)

- **Backup erstellen** speichert eine Kopie der Datenbank an einem Ort Ihrer Wahl. Machen Sie regelmässig Backups, und vor grösseren Änderungen.
- **Backup wiederherstellen** ersetzt den Inhalt der aktuellen Datenbank durch das Backup (es wird nicht zusammengeführt). Ihre bisherigen Daten werden vorher gesichert, die App sagt Ihnen, wo.

## Excel-Import und -Export

Artikel, Kunden und Variantengruppen lassen sich in eine Excel-Datei (`.xlsx`) exportieren. Die exportierte Datei dient zugleich als Vorlage: Bearbeiten Sie sie in Excel oder LibreOffice und importieren Sie sie wieder (`.xlsx` oder `.ods`). So ändern Sie viele Einträge auf einmal oder erfassen viele Artikel.

- Bevor etwas geschrieben wird, zeigt die App alle Änderungen. Eine Datei mit einem Fehler wird gar nicht importiert.
- Ein Import löscht nie etwas.
- Behalten Sie den Aufbau der exportierten Datei genau bei: gleiches Blatt, gleiche Spaltenüberschriften in gleicher Reihenfolge, ab A1. Nur weitere Optionsspalten (**Option 4**, …) dürfen am Ende ergänzt werden.
- Produktuntergruppen werden über die IDs zugewiesen, die auf einem Blatt der Artikeldatei stehen.

### Viele Artikel mit Varianten erfassen

1. Erfassen Sie die Produktuntergruppen in der App.
2. Erfassen Sie die Variantengruppen mit allen Werten (in der App oder mit ihrer eigenen Excel-Datei), bevor Sie Artikel importieren.
3. Exportieren Sie die Artikeldatei neu, damit die Auswahllisten die neuen Werte enthalten.
4. Fügen Sie pro Artikel eine Zeile hinzu. Lassen Sie **Art-Nr.** und **Variante von** leer und geben Sie allen Zeilen eines Produkts denselben **Namen**. Die Zeile ohne Optionen wird der Basisartikel, jede Zeile mit Optionen eine Variante mit eigener, erzeugter Nummer.
5. Importieren Sie die Datei einmal.

Zwei verschiedene Produkte in einer Datei brauchen verschiedene Namen, sonst werden sie zu einem.

## Speicherort der Datenbank

Standardmässig liegt die Datenbank in `%APPDATA%\ch.swen-loeffler.tinysales\`. Unter **Einstellungen → Daten → Datenbank** wählen Sie einen anderen Ort, zum Beispiel ein NAS, das mehrere Computer teilen. Lässt sich die Datenbank beim Start nicht öffnen, zeigt die App den Grund und bietet Abhilfe an (zum Beispiel nochmals versuchen, sobald das NAS erreichbar ist).

## Updates

Die App sucht beim Start nach einer neuen Version, und auf Wunsch unter **Einstellungen → System**. Sie lädt das Update herunter, prüft es, installiert es und startet neu. Bevor ein Update die Datenbank verändert, wird daneben eine Kopie gespeichert (`tiny-sales-before-update-<Zeit>.db`).

> Bei einer Datenbank, die mehrere Computer teilen, aktualisieren Sie **alle** Computer gleichzeitig. Eine App verweigert eine Datenbank, die eine neuere Version schon verändert hat.

## Testmodus

Unter **Einstellungen → System** können Sie in einem Testmodus mit eigener Datenbank etwas ausprobieren, ohne Ihre echten Daten anzufassen.
