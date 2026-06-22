# Invoice and Estimate Mobile App

This app creates invoices and estimates from a phone-friendly form. It includes print/PDF layouts based on the provided examples and can be built into an Android APK with GitHub Actions.

## Use Locally

Open `www/index.html` in a browser, or run:

```bash
npm install
npm start
```

## Build APK Without Android Studio

1. Push this folder to your GitHub repository.
2. Open the repository on GitHub.
3. Go to **Actions**.
4. Run **Build Android APK**.
5. Download the generated `invoice-estimate-debug-apk` artifact.

Android users may need to allow **Install unknown apps** when installing a directly shared APK.

## Notes

The **PDF / Print** button opens the device print dialog. Choose **Save as PDF** to export a PDF with the invoice or estimate layout.
