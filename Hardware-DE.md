[🇬🇧 English](Hardware) · 🇩🇪 Deutsch

# Bondrucker, Kassenschublade und Kartenterminal

Diese Einstellungen gelten **pro Computer**, weil jeder Computer seinen eigenen Drucker hat.

## Normaler Drucker (A4 oder A5)

![Druckereinstellungen unter Belege & Rechnungen](images/settings-documents.png)

Wählen Sie unter **Einstellungen → Belege & Rechnungen** den Drucker und das Papierformat. Quittungen öffnen dann den Windows-Druckdialog.

## Bondrucker

Ein USB-Bondrucker druckt direkt, ohne Dialog. Unterstützt werden Drucker mit ESC/POS (Epson, Bixolon, Citizen und die meisten anderen, mit Logo) und Star Line Mode (Star Micronics, ohne Logo). Drucker, die nur Grafik drucken können, etwa der Star TSP100, werden nicht unterstützt. Sie drucken weiter über den Windows-Dialog.

1. Installieren Sie den Drucker in Windows (mit dem Treiber des Herstellers oder dem Windows-Treiber «Generic / Text Only»). Manche USB-Drucker bieten stattdessen einen COM-Anschluss, auch der funktioniert.
2. Wählen Sie ihn unter **Einstellungen → Belege & Rechnungen** und stellen Sie Papierbreite (80 mm mit 48 oder 42 Zeichen pro Zeile, oder 58 mm mit 32), Logo und Papierschnitt ein.
3. Drucken Sie die **Testseite**, um Breite und Umlaute zu prüfen.

Schalten Sie den automatischen Druck ein, wenn jeder Verkauf gleich eine Quittung drucken soll. In der Verkaufsliste druckt **Kopie auf Bondrucker drucken** eine Quittung nochmals.

## Kassenschublade

Eine am Bondrucker angeschlossene Schublade kann sich öffnen, wenn eine Barzahlung bestätigt werden soll und wenn eine Retoure bar zurückgezahlt wird. **Kassenschublade öffnen** in der Kasse öffnet sie von Hand.

## Kartenterminal (SumUp Solo)

Einrichten unter **Einstellungen → System → Kartenterminal**:

1. Erstellen Sie in Ihrem SumUp-Konto (me.sumup.com → Einstellungen → Für Entwickler) einen **API-Schlüssel** und notieren Sie Ihren **Händlercode**.
2. Tragen Sie beides in der App ein, dazu den Code, den der Solo unter Connections → API → Connect anzeigt.

Der Schlüssel wird nur auf diesem Computer verschlüsselt gespeichert und muss auf einem anderen Computer neu eingegeben werden.

Mit eingerichtetem Terminal sendet **Verbuchen** zuerst den genauen Betrag ans Terminal und bucht den Verkauf erst, wenn SumUp ihn als bezahlt meldet. **Abbrechen** stoppt die Zahlung, solange das Terminal auf die Karte wartet. Wurde die Karte schon belastet, ist nur noch das Verbuchen möglich. Eine geschlossene Kasse oder eine neu gestartete App nimmt die Zahlung wieder auf, statt zweimal zu belasten.

Der Solo nimmt Karte und TWINT an, deshalb zeigt die Kasse dann einen einzigen Knopf **Karte/Twint**.

> Das Terminal ignoriert den Testmodus und belastet echtes Geld, ausser Sie richten ein SumUp-Testkonto ein.

Eine Zahlung, deren Verkauf nie verbucht wurde (zum Beispiel weil eine andere Kasse ihn zuerst abgeschlossen hat), steht in den Einstellungen unter **Nicht verbuchte Kartenzahlungen**. Prüfen Sie sie, erstatten Sie sie im SumUp-Konto zurück und entfernen Sie sie dann aus der Liste.

Zum Bezahlen auf dem Handy siehe [Handys und zweiter Computer](Multiple-Devices-DE).
