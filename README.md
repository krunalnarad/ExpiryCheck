# ExpiryCheck

A simple web app for Indian shopkeepers to track product expiry dates, stock and customer credit (udhaar).

**Live app:** https://expirycheck-6fa5e.web.app

## Why

In a small store, products expire quietly on the shelf and customer credit is often written in a notebook. Both cost real money. ExpiryCheck puts them in one easy app that works on a phone.

## Features

- **Items:** add a product with its company, quantity, price, buying date, expiry date and distributor. Products with the same name are grouped together, and each company shows its own quantity.
- **Daily task:** a list of expired items and items expiring in the next 2 days, with a notification bell.
- **Borrow (udhaar):** customer-wise credit with payments, payment method and balance.
- **Sales:** total, monthly and today's sales, built from the payments received.
- **UPI payments:** shows a QR code made from the shopkeeper's own UPI ID and the amount.
- **Search:** search by text or by voice on every page.
- **Languages:** English and 10 Indian languages (Hindi, Marathi, Gujarati, Bengali, Tamil, Telugu, Kannada, Malayalam, Punjabi, Odia).
- **Login:** mobile number or email with a password, or sign in with Google.
- **Extras:** dark mode, photos for items and profile, and it installs on a phone like an app.

## Built with

- HTML, CSS and JavaScript (one page, no framework)
- Firebase Hosting
- Google Identity Services for Google sign-in

## Run it on your computer

1. Download or clone this repository.
2. Open `index.html` in a browser, or use the Live Server extension in VS Code.

Voice search, the camera and the install option need a secure address (`https://` or `localhost`).

## Good to know

- Data (items, borrow records, payments, accounts) is saved in the browser on each device, so it does not sync between devices yet.
- A UPI payment cannot be detected automatically by a plain web page. The shopkeeper marks the payment as received.

## Roadmap

- Move accounts and data online so they sync across devices
- Daily push reminders for expiring items
- More Indian languages, reviewed by native speakers

## Feedback

Ideas and bug reports are welcome. Please open an issue.
