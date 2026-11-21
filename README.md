# QRCraft Pro: QR Code Generator and Scanner

A single-page web app that creates and scans QR codes in the browser. Everything runs client-side; nothing is sent to a server.

**Live demo:** [sameeulkhondokerjisan.github.io/qr-code-generator](https://sameeulkhondokerjisan.github.io/qr-code-generator/)

## Features

- QR codes for URLs, plain text, Wi-Fi logins, contact cards (vCard), e-mail, SMS and map locations
- Size, foreground and background colour, and error-correction level controls
- Optional logo overlay in the centre of the code
- PNG download
- Camera scanner that decodes QR codes with the device camera
- History saved in the browser (LocalStorage), with search and JSON export
- Dark and light themes

## Technologies

- HTML, CSS and JavaScript in one file (`qr.html`)
- [qrcode-generator](https://www.npmjs.com/package/qrcode-generator) to draw codes and [jsQR](https://www.npmjs.com/package/jsqr) to read them, both loaded from jsDelivr
- Browser LocalStorage and the camera (getUserMedia) API

## Run Locally

Open `qr.html` in a browser. The camera scanner needs the page to be served over HTTPS or from `localhost`, for example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/qr.html
```
