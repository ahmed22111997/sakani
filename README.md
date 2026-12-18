# Sakani

Bedspace and partition management for shared housing in Dubai, in one HTML file.

## Features

- **Flats, rooms and units**: each unit is a bedspace, partition, private room or master room, and shows as vacant or occupied.
- **Tenants**: who lives in which unit, their rent, deposit and move-in date.
- **Rent and invoices**: a numbered monthly invoice for each tenant, sent on WhatsApp in one tap.
- **Payments**: record cash or transfer payments, see who is late and send a WhatsApp receipt.
- **Reminders**: a Remind button opens WhatsApp with a ready message and the amount due.
- **Expenses**: DEWA, landlord rent, internet and more, with a button to copy last month's bills.
- **Maintenance**: log an issue, track it until it is fixed, and update the tenant.
- **Reports**: net profit per flat, a 6-month chart and a breakdown by unit type.

## Run it

Open `index.html` in any browser. You don't need to install or build anything.

To try it, click **Try it with sample data**. You can clear the sample data later in **Settings**.

## Host it free on GitHub Pages

1. In the repository, go to **Settings → Pages**.
2. Under **Source**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.
3. After a minute the app is live at `https://<your-username>.github.io/sakani/`.

## Data

When hosted outside Claude, the app saves data in each browser's local storage. Data stays on that device and browser only and isn't shared between users. Before real customers use it, the app needs sign-in and an online database.
