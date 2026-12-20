🇬🇧 English · [🇩🇪 Deutsch](Multiple-Devices-DE)

# Phones and a second computer

One computer is the **main till**. Other devices in the same local network work with its data. No internet is needed, so this also works with a small mobile router at an event.

## Start sharing

![Settings: Geräte](images/settings-devices.png)

On the main till open **Einstellungen → Geräte → Freigabe starten**, or press **Handy verbinden** in the checkout. Windows asks once whether Tiny Sales may be reached in the network: allow **private networks** (the network must be set to private in Windows).

## Phones

![Connecting a phone with the QR code](images/phone-connect.png)
![The phone page with a sale](images/phone.png)


1. Scan the QR code shown at the main till. A page opens in the phone's browser; nothing has to be installed.
2. Scan the QR code of an article label (take a photo with the camera button from about 20 cm), or type the article number or name.
3. Set quantities, extra information per article and a name for the sale.
4. Send it to the tills.

The sale opens at every till as a new tab, with a notice for a few seconds. Whichever till is free completes it. Discounts are given at the till. The sale you are putting together stays on the phone when you close the page.

### Paying by card on the phone (Tap to Pay)

**Mit Karte zahlen (Tap to Pay)** lets the customer pay on the phone without going to the till. It needs the SumUp Business app, installed and signed in on the phone, and the settings under **Einstellungen → System → Kartenterminal** on the main till (including the **Affiliate-Key**). If the payment does not show up, use **Zahlung prüfen**.

## A second computer

1. On the main till start sharing and generate a code (valid for 10 minutes and one computer).
2. On the second computer open **Einstellungen → Geräte → Mit einer Hauptkasse verbinden** and enter the main till's address and the code.

The second computer now works on the main till's data instead of its own, for example one takes orders while the other is the till. A banner shows the connection. If the main till does not answer, the app says so and offers to try again, or to work on the computer's own data again (which stay untouched meanwhile).

- Changes show at the other computers at once.
- Open sales are the same at every till. If a sale was already completed or cancelled at another till, you get the message «Dieser Verkauf wurde an einer anderen Kasse abgeschlossen oder abgebrochen» and nothing is booked twice.
- Printer, paper size and colour stay per computer.
- Excel import and export, backups, test mode and choosing the database only work at the main till.
- Both computers must run the **same version** of the app.

## Customer display

![Connecting a customer display](images/display-connect.png)
![What the customer sees while paying](images/display-sale.png)


A tablet can show the customer their sale: articles, prices, discounts and total, then a thank-you. Press **Kundendisplay** in the checkout and scan the QR code with the tablet (it works once and for 10 minutes). Tap once on the tablet to keep the screen on, and use the full-screen button.

## Disconnecting

A device stays connected, even after the main till restarts, until you disconnect it at the main till (each on its own, or all with **Freigabe beenden**). A phone is disconnected automatically 12 hours after it last sent a sale.
