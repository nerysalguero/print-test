# print-test

A one-page test of receipt printing for Fenix (v2), opened in Chrome on Android:

1. Android's print screen (`window.print`), the way v1 prints on the POS.
2. Bluetooth Classic, straight from the page (Web Serial over Bluetooth, Chrome 138 or newer).
3. Bluetooth Low Energy, straight from the page (Web Bluetooth).

It prints a sample receipt with a QR code as ESC/POS commands, with settings for paper width,
letters per line, text size, QR mode and accents. **No data:** the page loads nothing from the
network, sends nothing, and keeps only its settings and a test counter in the browser.

`index.html` is built from `print-test/index.src.html` in Fenix's private v2 repository; the QR library inlined in it is
[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 by Kazuhiko Arase (MIT).
