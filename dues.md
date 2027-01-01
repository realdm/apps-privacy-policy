# Privacy Policy

*Last updated: December 31, 2026*

This policy covers Dues, a bill and subscription tracker for Android.

- **App:** Dues: Bill Tracker & Planner
- **Developer:** ABCDARIO
- **Email:** privacy@abcdar.io

## 1. Summary

- What you enter in Dues is stored on your phone. We have no server and never receive it.
- There are no accounts and no ads.
- Dues sends anonymous usage events, such as "a bill was added" or "Settings was opened", so we can see how the app is used, and roughly where. They can include a category, but never names, companies, what you pay or when. The app shows you the latest ones, and you can switch them off.
- Dues never connects to your bank or to the companies you pay.
- The app goes online for four things: company logos, exchange rates, Google Play purchases and those events.
- Your prices, payment dates and notes are never sent over the internet by the app.

## 2. Information stored on your phone

Dues saves what you enter: the names of your bills and subscriptions, websites, prices, payment dates, categories, notes, price history and your settings, including your payday if you set one. It also keeps downloaded logos, the latest exchange rates and whether you have bought the lifetime unlock.

The app opts out of Android's automatic cloud backup, so your records are not copied to your Google account that way.

## 3. Information sent over the internet

Like any internet service, each service below can see the IP address a request comes from, along with basic technical details such as the Android version.

### Company logos (Brandfetch)

To show a logo, Dues asks Brandfetch for it using the company's website address, such as netflix.com. This happens for the bills and subscriptions you add with a website and for the companies shown on the Add screen. Some logos are built into the app and need no request. Brandfetch can therefore see which logos were requested from your IP address.

If you choose to search online for a company, the name you typed is sent to Brandfetch.

Your prices, dates and notes are not included. You can switch **Company logos** off in Settings. That also turns off online search, so nothing more is sent to Brandfetch.

### Exchange rates (Frankfurter)

About once a day when you use it, Dues downloads currency rates from Frankfurter. The request is the same for everyone and says nothing about your currencies, bills or subscriptions.

### Purchases (Google Play)

Google Play handles the one-time purchase. We don't receive your card details. Google shows us order information, such as the order number, the date, the price and the country. Google's billing software, which is part of the app, may also send Google technical information about how it is working.

Dues checks with Google Play on your phone whether you own the unlock. We don't send your purchase to a server of ours.

### Usage events (Mixpanel)

Dues sends usage events to Mixpanel, an analytics service, so we can see which parts of the app are used and where it falls short.

Up to version 1.0.6, there are five, each sent at most once: the app is first opened, a first bill or subscription is added, a payday is set, the payment screen is opened and the lifetime unlock is bought.

From version 1.0.7, Dues also sends an event each time you:

- open the app or one of its screens
- add, edit, cancel, restart or delete a bill or subscription, or record a payment
- open a company's cancellation page from the app (not which company)
- change a setting, or save or restore a backup
- open the payment screen, start a purchase, or finish, cancel or fail one
- have an assistant on your phone add or change a bill

Each event contains its name, the time, the app version and a random ID created for this installation. From version 1.0.7, events other than those first five can also contain:

- whether you have the lifetime unlock, your default currency, how many active bills and subscriptions you track, and whether reminders, logos, assistant access and a payday are on
- for a bill or subscription: its category (such as "home" or "health"), how often it repeats, and whether it is a trial or its amount varies
- for a setting: what you chose, such as the theme or how many days ahead to be reminded
- for a purchase: the price of the unlock, its currency, roughly how long the checkout took, and why it failed if it did
- the campaign tags on the store link you installed from, such as "reddit", which Google Play gives the app

Events never include the names of your bills, subscriptions or companies, what you pay for them, payment dates, your payday's date or notes. The random ID isn't based on your phone, your Google account or anything you entered, and we don't use an advertising ID.

From version 1.0.4, Mixpanel uses the IP address each event comes from to add an approximate city, region and country, so we can see where Dues is used. Mixpanel says it doesn't keep the IP address itself. Dues never asks for your phone's location. Mixpanel stores this information in the United States.

The first event is sent when you first open the app. From version 1.0.3, you can switch events off at any time under **Anonymous usage** in Settings: nothing more is sent, and any still waiting to go are deleted. The same screen lists the events from your phone (from version 1.0.7, those first five and the latest 100 others), with the time, the exact data your phone sent and your random ID, and keeps that list after you switch off. Uninstalling Dues, or clearing its storage, deletes the ID from your phone.

## 4. Reminders

If you turn reminders on, your phone creates them itself. They show the bill or subscription's name and price, and may be visible on your lock screen, depending on your phone's settings. If you hide amounts in the app, reminders hide the price too.

## 5. Backups

Dues only creates a backup when you ask for one. You choose where to save the file. If you pick a cloud folder, that provider stores it under its own policy.

**The backup file is not encrypted.** Anyone who can open it can read it, so keep it somewhere you trust. Dues signs the file so it can tell if it was changed after it was saved, and won't restore one that was.

## 6. Services that receive data

These companies handle data under their own policies:

- [Brandfetch](https://brandfetch.com/): company logos and company search
- [Frankfurter](https://frankfurter.dev/): exchange rates
- [Google](https://policies.google.com/privacy): Google Play purchases
- [Mixpanel](https://mixpanel.com/legal/privacy-policy/): usage events

We don't sell your data, and we don't share it with anyone else.

## 7. Keeping and deleting your data

Your records stay on your phone until you delete them. You can delete a bill or subscription in the app at any time. Uninstalling Dues, or clearing its storage in Android's settings, removes everything it saved on the phone. Backup files you saved elsewhere stay until you delete them.

We have no copy of your records, so we can't recover, view or delete them for you.

Events already sent stay in our Mixpanel account. They carry only a random ID, so we can't tell which ones came from you unless you give us that ID. To have them deleted, email us the ID shown under **Anonymous usage** in Settings. Copy it before you uninstall Dues, because it can't be recovered afterwards.

## 8. Security

Requests to these services are encrypted in transit. On your phone, your records are protected by Android's app storage and your screen lock. No method of storing data is completely secure.

## 9. Children

Dues is not directed at children, and we don't knowingly collect personal information from them.

## 10. Changes to this policy

If this policy changes, we will update the date at the top. If the app starts collecting or sending something new, we will update this policy before that version is released.

## 11. Contact

For privacy questions, email privacy@abcdar.io. If you write to us, we use your email address and message only to reply.
