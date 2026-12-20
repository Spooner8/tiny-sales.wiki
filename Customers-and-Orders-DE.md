[🇬🇧 English](Customers-and-Orders) · 🇩🇪 Deutsch

# Kunden und Aufträge

## Kunden

![Die Kundenliste](images/customers.png)

Ein Kunde braucht einen Vornamen, einen Nachnamen oder eine Firma (mindestens eines davon). Ein Kunde, der nur mit der Firma bekannt ist, wird unter der Firma geführt, und Briefe beginnen mit `Sehr geehrte Damen und Herren`.

- **Postleitzahl und Ort:** Für die Schweiz, Liechtenstein, Deutschland, Österreich, Frankreich und Italien wird der Ort ausgefüllt, sobald Sie die Postleitzahl tippen. Teilen sich mehrere Orte die Postleitzahl, werden sie unter dem Feld angeboten. Einen von Hand getippten Ort ersetzt die App nie.
- **Telefonnummern**, die ohne Leerzeichen getippt werden, erscheinen formatiert (`0791234567` → `079 123 45 67`). Die Suche findet eine Nummer in beiden Schreibweisen.
- **Anrede:** Jeder Kunde wird mit *Sie* (Standard) oder *Du* angesprochen. Rechnungen und Mahnungen richten Anrede und Schlusszeilen danach.

## Aufträge

![Die Auftragsliste](images/orders.png)


![Ein Auftrag mit Notizen pro Zeile und für den ganzen Auftrag](images/order.png)

Mit Aufträgen nehmen Sie Arbeiten im Voraus entgegen, zum Beispiel bedruckte Shirts.

- Fügen Sie dem Auftrag Artikel hinzu. Die Preise werden beim Hinzufügen festgehalten. Wie an der Kasse können Sie den Einzelpreis einer Zeile überschreiben.
- Jede Zeile kann eine Notiz haben (z. B. den Namen zum Bedrucken). Der ganze Auftrag kann eine Notiz haben (z. B. «Lieferung bis 20.12.»), die auf Auftragsbestätigung, Lieferschein und Rechnung gedruckt wird.
- Der **Produktionsstatus** zeigt den Stand: offen, Material bestellen, Material bestellt, bereit für Produktion, produziert, geliefert.
- Der Lagerbestand wird bei der Suche nur zur Information angezeigt, z. B. um Lieferzeiten abzuschätzen. Aufträge reservieren kein Lager.
- Bei einem Produkt mit Varianten zeigt **Variante wählen** eine Auswahl pro Variantengruppe.

![Eine Variante nach Grösse und Farbe wählen](images/variant-chooser.png)

### Dokumente

- **Auftragsbestätigung** – für den Kunden (A4). Ungespeicherte Änderungen werden vorher gespeichert.
- **Lieferschein** – die Artikel mit Menge und Notizen, ohne Preise, datiert auf den Tag, an dem er geöffnet wird.

Beide können über den Druckdialog gedruckt oder als PDF gespeichert werden.

### Abrechnen

Ein Auftrag wird abgerechnet

- an der Kasse (Bar, TWINT, Karte), auch über **Auftrag abrechnen**, oder
- per Rechnung, siehe [Rechnungen und Mahnungen](Invoices-and-Reminders-DE).

Das Abrechnen verbucht den Verkauf: Er erscheint in der Verkaufsliste und der Statistik, und der Lagerbestand wird abgebucht. Ein abgerechneter Auftrag bleibt unter **Aufträge**, bis er geliefert und bezahlt oder vollständig retourniert ist.
