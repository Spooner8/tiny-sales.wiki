🇬🇧 English · [🇩🇪 Deutsch](Customers-and-Orders-DE)

# Customers and orders

## Customers

![The customer list](images/customers.png)

A customer needs a first name, a last name or a company (at least one). A customer known only by the company is listed under the company, and letters start with `Sehr geehrte Damen und Herren`.

- **Postal code and place:** for Switzerland, Liechtenstein, Germany, Austria, France and Italy the place is filled in as soon as you type the postal code. If several places share the code, they are offered below the field. A place you type yourself is never replaced.
- **Phone numbers** typed without spaces are shown formatted (`0791234567` → `079 123 45 67`). The search finds a number either way.
- **Anrede:** each customer is addressed with *Sie* (default) or *Du*. Invoices and reminders follow it in the salutation and closing lines.

## Orders

![The order list](images/orders.png)


![An order with notes per line and for the whole order](images/order.png)

Use orders to take work in advance, for example printed shirts.

- Add articles to an order. Prices are fixed when a line is added; a line's unit price can be typed over like at the checkout.
- Each line can have a note (e.g. the name to print). The whole order can have a note (e.g. «Lieferung bis 20.12.»), printed on the order confirmation, delivery note and invoice.
- The **production status** shows where the order stands: open, material to order, material ordered, ready for production, produced, delivered.
- Stock is shown while searching, for information only, e.g. to estimate delivery times. Orders do not reserve stock.
- For a product with variants, **Variante wählen** shows one dropdown per option group.

![Picking a variant by size and colour](images/variant-chooser.png)

### Documents

- **Auftragsbestätigung** – the order confirmation for the customer (A4). Unsaved changes are saved first.
- **Lieferschein** – the delivery note: the articles with quantity and notes, without prices, dated the day it is opened.

Both can be printed or saved as PDF through the print dialog.

### Billing

An order is billed

- at the checkout (cash, TWINT, card), also via **Auftrag abrechnen**, or
- by invoice, see [Invoices and reminders](Invoices-and-Reminders).

Billing books the sale: it appears in the sales history and statistics and the stock is deducted. A billed order stays under **Aufträge** until it is delivered and paid, or fully returned.
