# 🦺 SafeWalk (Safety Walk)

A sleek, mobile-friendly web application designed for conducting factory and facility safety inspections. It runs entirely in the browser, stores your progress locally, and generates a formatted Excel report complete with photos and an analytical matrix.

## ✨ Features

*   **Offline-Ready Auto-Save:** Automatically saves your progress to your browser's local storage so you can close the app and resume your walk later.
*   **Rich Data Logging:** Log observations with custom descriptions and corrective actions.
*   **Categorization:** Tag issues by **Risk Level** (High, Medium, Low) and **Type** (Fire, Electrical, Physical, Environmental, General, or Custom).
*   **Photo Integration:** Attach multiple photos directly from your device's camera or gallery for each observation.
*   **Automated Excel Exports:** Generates a professional Excel (`.xlsx`) file containing:
    *   A formatted inspection report sheet with embedded, scaled images.
    *   Data validation dropdowns for subsequent status tracking.
    *   An auto-calculating **Risk × Type Matrix** heatmap.

## 🚀 How to Use

Since this app is built as a single, standalone HTML file, getting started is incredibly simple:

1. Download or clone this repository.
2. Open `index.html` directly in your web browser (works great on mobile browsers too).
3. Enter your facility/location name and start logging!
4. When finished, click **Export Excel report** to download your findings.

## 🛠️ Technologies Used

*   **HTML5 / CSS3 / Vanilla JavaScript** (Zero complex build steps or heavy UI frameworks)
*   [ExcelJS](https://github.com/exceljs/exceljs) - For generating the complex, multi-sheet Excel workbooks entirely client-side.
*   [FileSaver.js](https://github.com/eligrey/FileSaver.js) - For triggering the download of the generated report.

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
