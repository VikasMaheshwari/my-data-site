# My Data Site — GitHub Pages

A static data-publishing website. Supports text, images, and CSV tables (with one-click "Copy for Excel").

## File Structure

```
├── index.html          ← The website (don't edit unless you want to change design)
├── content.json        ← Edit THIS to control what appears on the site
└── data/
    ├── sales.csv       ← Your CSV files go here
    ├── inventory.csv
    └── chart.png       ← Your images go here
```

---

## 🚀 Deploy to GitHub Pages (one-time setup)

### Step 1 — Create a GitHub repo

1. Go to https://github.com/new
2. Name it anything, e.g. `my-data-site`
3. Set it to **Public** (required for free GitHub Pages)
4. Click **Create repository**

### Step 2 — Push these files

```bash
cd /path/to/this/folder
git init
git add .
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/my-data-site.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo → **Settings** → **Pages**
2. Under **Source**, select **GitHub Actions**
3. Save

That's it! Your site will be live at:
**https://YOUR_USERNAME.github.io/my-data-site/**

(The first deploy takes ~1 minute. Check the **Actions** tab to see progress.)

---

## ✏️ How to Update Content

### Add / change text, images, or tables

Edit `content.json`. Each entry in `"sections"` is one block on the page.

**Text block:**
```json
{
  "id": "intro",
  "type": "text",
  "label": "Section Tag",
  "heading": "Section Title",
  "content": ["Paragraph one.", "Paragraph two."]
}
```

**Table block (from CSV):**
```json
{
  "id": "my-table",
  "type": "table",
  "label": "Dataset 01",
  "heading": "My Data",
  "src": "data/myfile.csv"
}
```

**Image block:**
```json
{
  "id": "chart",
  "type": "image",
  "label": "Chart",
  "heading": "Revenue Chart",
  "src": "data/chart.png",
  "caption": "Caption text here"
}
```

### Upload new CSV or image

1. Drop the file into the `data/` folder
2. Reference it in `content.json` via `"src": "data/yourfile.csv"`

### Publish changes

```bash
git add .
git commit -m "Update data"
git push
```

GitHub Actions automatically redeploys within ~30 seconds.

---

## 📋 Excel Copy

Every table has a **"Copy for Excel"** button. Click it, open Excel, and press Ctrl+V (or Cmd+V). Columns paste correctly because the copy uses tab-separated values (TSV).
