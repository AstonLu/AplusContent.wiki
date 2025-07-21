# 📘 AplusContent Wiki

## 👥 Project Background & Acknowledgements

This project was initiated in 2025 under the strategic direction of **Rex**, Head of Commercial PC for ASUS Asia-Pacific.  
Research and early use-case discovery were led by the ASUS Indonesia Commercial Team under the leadership of **Yulianto**.

The successful completion of this website would not have been possible without the tremendous support and collaboration from the entire Commercial Department, including (in alphabetical order):  
**Aldy**, **Angelina**, **Cassidy**, **David**, **Dendi**, **Hadi**, **Kevin**, **Syaiful**, **Vasilisa**, **Verry**, and many other amazing teammates.

The front-end build, automation logic, and deployment were completed by **Aston Lu (Lu Hsin-Chen)** during his summer internship at ASUS Indonesia in 2025.

---

## 🧭 Overview

**AplusContent** is a lightweight, auto-updating product spec and content search tool built for internal and external use. It enables dealers and internal teams to quickly find:

- ✅ Product specifications (panel size, OS, CPU, warranty, etc.)
- ✅ Asset download links (images, brochures, A+ content)
- ✅ Direct links to shared Google Drive folders

This site is automatically synced from a master Excel file via GitHub Actions.

---

## 🔎 How to Use

1. **Visit the website:**  
   👉 [https://astonlu.github.io/AplusContent](https://astonlu.github.io/AplusContent)

2. **Search by Product Name**  
   - Example: `B9403`, `D5`, `CX1500`, `VivoBook`

3. **View results**
   - Product name / part number
   - Specs (OS, CPU, RAM, SSD, warranty, etc.)
   - Asset links and preview images

4. **Click “Visit Link”**  
   - Opens a shared folder on Google Drive for downloads

---

## 🔁 How It Updates

- Source file: `A+ Content Source (ForWeb).xlsx` (on OneDrive)
- You must save as `CSV UTF-8 (.csv)`
- Uploaded to GitHub via auto-sync
- Website will auto-refresh ~3 minutes after upload

---

## 🛠️ Update SOP

1. Download the latest Excel template from OneDrive
2. Edit content (add products, update specs or links)
3. Save as `A+ Content Source (ForWeb).csv`
4. Make sure:
   - CSV format = UTF-8
   - File name must NOT include `(1)` or extra suffix
5. Upload to the GitHub folder or wait for auto-push
6. Wait ~3 minutes → site will auto-update

---

## 🧩 Common Issues

| Issue                      | Solution                            |
|---------------------------|-------------------------------------|
| No result found           | Check if name spelling is correct   |
| Image/link not working    | Update Google Drive permissions     |
| Wrong specs               | Fix in Excel and re-upload          |
| “Visit Link” broken       | Make sure correct folder URL exists |

---

## 👨‍💻 Built With

- [PapaParse](https://www.papaparse.com/) – for reading CSV
- Vanilla JavaScript – for UI & logic
- GitHub Actions – for automation
- GitHub Pages – for hosting

---

## 📈 Roadmap

- 🌐 Multi-language support
- 📱 Mobile UI optimization
- 🔐 Restricted access for dealer version
- 📊 Usage tracking and logs

---

## ✉️ Contact

Hi, I'm **Aston (Lu Hsin-Chen)** — a summer intern at ASUS Commercial Division (2025).  
If this tool encounters any critical issues or blockers beyond your control, feel free to reach out to me directly. I'm happy to help whenever possible.

📧 **astonhc.lu@gmail.com**
