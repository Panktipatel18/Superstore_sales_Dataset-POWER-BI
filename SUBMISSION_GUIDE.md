# 📝 Submission Guide – Superstore Sales Dashboard

**Author:** Pankti Patel
**Project:** Superstore Sales Dashboard (Power BI)

Follow these steps in order to get the project ready and submitted.

---

## ✅ Step 1: Final Project Check

Open `Superstore_Sales_Dashboard.pbix` in Power BI Desktop and confirm:

- [ ] Both pages open without errors (Page 1 – Overview, Page 2 – Order Details)
- [ ] All four KPI cards show values: Total Sales, Total Orders, Total Customers, Average Sales
- [ ] Both bar charts load (Revenue by Category, Sales by Region)
- [ ] Region and Category slicers filter every visual
- [ ] Fix the **Total Customers** card so it uses *Distinct Count* of `Customer ID` (it currently uses a minimum aggregation)
- [ ] Fix the chart subtitle typo: "Consumer **$** Corporate Segments" → "Consumer **&** Corporate Segments"
- [ ] Rename pages from "Page 1 / Page 2" to meaningful names, such as "Sales Overview" and "Order Details"
- [ ] Save the file (**Ctrl + S**)

---

## 📸 Step 2: Take Screenshots

1. Open **Page 1** in Power BI Desktop.
2. Use **File → Export → Export to PDF**, or take a screenshot (**Windows + Shift + S**).
3. Repeat for **Page 2**.
4. Save as:
   - `images/page1_overview.png`
   - `images/page2_details.png`

---

## 🎥 Step 3: Record the Walkthrough Video

**Length:** 2 to 4 minutes

**Suggested flow:**

1. **Introduce yourself and the project** (15 sec): your name, dataset, goal.
2. **Show Page 1** (60 sec): explain each KPI card, then the category and region charts.
3. **Demonstrate slicers** (30 sec): filter by Region, then by Category, and show how the visuals change.
4. **Show Page 2** (30 sec): the order-level table and the date hierarchy drill-down.
5. **Share key insights** (30 sec): best category, best region, average sales.
6. **Close** (10 sec): tools used and a thank you.

**Tips:**
- Use a free recorder such as Xbox Game Bar (**Windows + G**), OBS Studio, or Loom.
- Record in a quiet place and speak clearly.
- Close unrelated tabs and notifications first.

---

## ☁️ Step 4: Upload to Google Drive

1. Upload the `.pbix` file and the video to Google Drive.
2. Right-click each file → **Share** → set access to **Anyone with the link → Viewer**.
3. Copy each link and test it in an incognito window to confirm it opens.
4. Make sure the video link in the **Project Links** table in `README.md` opens correctly.

---

## 🐙 Step 5: Upload to GitHub (if required)

**Using the website (easiest):**

1. Sign in at [github.com](https://github.com) and click **New repository**.
2. Name it `Superstore-Sales-Dashboard-PowerBI`, set it to **Public**, and click **Create repository**.
3. Click **Add file → Upload files**.
4. Upload:
   - `Superstore_Sales_Dashboard.pbix`
   - `README.md`
   - the `images/` folder with both screenshots
5. Click **Commit changes**.

**Using Git commands:**

```bash
git init
git add .
git commit -m "Add Superstore Sales Dashboard project"
git branch -M main
git remote add origin https://github.com/<your-username>/Superstore-Sales-Dashboard-PowerBI.git
git push -u origin main
```

---

## 📦 Step 6: Final Submission Checklist

| Item | Done |
|---|---|
| `.pbix` file opens and works | ☐ |
| Screenshots added to `images/` | ☐ |
| `README.md` has the video link filled in | ☐ |
| "Key Insights" section in README filled in | ☐ |
| Google Drive links set to "Anyone with the link" | ☐ |
| Video is 2 to 4 minutes and audio is clear | ☐ |
| GitHub repository is public (if required) | ☐ |
| All links tested in an incognito window | ☐ |

---

## 📤 Step 7: Submit

Submit the following, as your instructor or platform requires:

1. **Project file link** (Google Drive)
2. **Video link** (Google Drive or YouTube)
3. **GitHub repository link** (if required)
4. **README.md** (included in the repository)

---

## ⚠️ Common Mistakes to Avoid

- Forgetting to set Drive links to public, so reviewers get "Access denied"
- Leaving placeholder text such as `your-video-link-here` in the README
- Submitting a video with no audio or one that is too long
- Not saving the `.pbix` file after final edits
- Broken image paths in the README (the folder must be named `images`)
