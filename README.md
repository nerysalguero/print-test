# print-test

A one-page test of receipt printing for Fenix (v2), opened in Chrome on Android:

1. Android's print screen (`window.print`), the way v1 prints on the POS.
2. Bluetooth Classic, straight from the page (Web Serial over Bluetooth, Chrome 138 or newer).
3. Bluetooth Low Energy, straight from the page (Web Bluetooth).

It prints a sample receipt with a QR code as ESC/POS commands, with settings for paper width,
letters per line, text size, QR mode and accents.

**v2 (Dec 3, 2026), after the first field test:** for Android's print screen the receipt is drawn
as an image that fills the width of an A4 page, so it prints at full width on any ISO paper size
from A4 down (the POS's print service shrinks each page to fit the paper it is given). For the
Bluetooth routes, a Texto or Imagen mode (Imagen sends the whole receipt as a picture, so accents
never depend on the printer's code pages), FS . to turn off the Chinese character mode many
cheap printers start in, a column ruler on the receipt, and a fourth button that prints the accented
letters under several code pages.

**v3 (Dec 3, 2026), after the second field test:** the POS's print service leaves a gap of about
4 mm between pages, which split the QR, so the QR is now kept whole on one page; 1 mm of white on each
side, since on A6 the service lost the last column of dots; Texto starts on WPC1252, the one code page
both test printers (a GOOJPRT PT-210 and a MUNBYN) printed right. **No data:** the page loads nothing from the
network, sends nothing, and keeps only its settings and a test counter in the browser.

`index.html` is built from `print-test/index.src.html` in Fenix's private v2 repository; the QR library inlined in it is
[qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) 1.4.4 by Kazuhiko Arase (MIT).
