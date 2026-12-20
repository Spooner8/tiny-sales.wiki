🇬🇧 English · [🇩🇪 Deutsch](Hardware-DE)

# Receipt printer, cash drawer and card terminal

These settings are saved **per computer**, because every computer has its own printer.

## Normal printer (A4 or A5)

![Printer settings under Belege & Rechnungen](images/settings-documents.png)

Under **Einstellungen → Belege & Rechnungen** choose the printer and the paper size. Receipts then open the Windows print dialog.

## Receipt printer

A USB receipt printer prints directly, without the dialog. Supported are printers that speak ESC/POS (Epson, Bixolon, Citizen and most others, with logo) and Star Line Mode (Star Micronics, without logo). Printers that can only print graphics, such as the Star TSP100, are not supported; they keep printing through the Windows dialog.

1. Install the printer in Windows (with the manufacturer's driver, or the Windows driver «Generic / Text Only»). Some USB printers instead offer a COM port, which can be used as well.
2. Under **Einstellungen → Belege & Rechnungen** select it and set the paper width (80 mm with 48 or 42 characters per line, or 58 mm with 32), logo and paper cut.
3. Print the **test page** to check width and umlauts.

Switch on automatic printing if every sale should print a receipt right away. In the sales history, **Kopie auf Bondrucker drucken** prints a receipt again.

## Cash drawer

A drawer connected to the receipt printer can open when a cash payment is to be confirmed and when a return is refunded in cash. **Kassenschublade öffnen** in the checkout opens it by hand.

## Card terminal (SumUp Solo)

Set up under **Einstellungen → System → Kartenterminal**:

1. In your SumUp account (me.sumup.com → Settings → For Developers) create an **API key** and note your **merchant code**.
2. Enter both in the app, and the code the Solo shows under Connections → API → Connect.

The key is stored encrypted on this computer only, so it must be entered again on another computer.

With a terminal set up, **Verbuchen** first sends the exact total to the terminal and books the sale only once SumUp reports it as paid. **Abbrechen** stops the payment while the terminal waits for a card. Once the card was charged, only booking is possible. A closed checkout or a restarted app picks the payment up again instead of charging twice.

The Solo takes card and TWINT, so the checkout then shows one button **Karte/Twint**.

> The terminal ignores test mode and charges real money, unless you set up a SumUp test account.

A payment whose sale was never booked (for example because another till completed it first) is listed under **Nicht verbuchte Kartenzahlungen** in the settings. Check it and refund it in the SumUp account, then remove it from the list.

For paying on a phone, see [Phones and a second computer](Multiple-Devices).
