# 📘 AplusContent Wiki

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

_Last updated: {{Your update date here}}_
