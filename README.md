# 🎓 Semester Grade System & Average Simulator

A single-page web app to test how Mid Semester and Final Semester marks affect your average, letter grade and GPA in real time.

## 🔗 Live Demo

**[▶ Open the Live App](https://suryarajput069.github.io/Semester-Grade-System-Average-Simulator/)**

## 📸 Screenshots

### Dashboard
<img width="1892" height="866" alt="Screenshot 2026-12-26 181136" src="https://github.com/user-attachments/assets/416605c9-7f7f-4867-9d48-641e5011b739" />

### Subject Controls
<img width="867" height="686" alt="Screenshot 2026-12-26 182405" src="https://github.com/user-attachments/assets/7b8d754f-261a-4946-b4d7-6a6f4ae30d16" />

### Performance Charts
<img width="503" height="695" alt="Screenshot 2026-12-26 182430" src="https://github.com/user-attachments/assets/b957621c-cde2-4975-adaa-ea15475b4860" />

## ✨ Features

- **Live results:** overall average, letter grade, GPA (10-point scale) and total marks update as you move the sliders.
- **Adjustable weightage:** set Mid Sem from 0% to 60% in steps of 5 (default 40% Mid, 60% Final), including a Final-only mode.
- **Pass/fail checks:** the 33/100 pass line applies to Mid Sem, Final Sem and the weighted total.
- **Baseline comparison:** save your current marks as a baseline and see the change in average and GPA.
- **Subject management:** add preset or custom subjects, rename them or remove them.
- **Charts:** subject-wise scores, and Mid vs Final vs Baseline vs Current average.

## 📊 Grading Scale

| Weighted score | Grade | Grade points |
|---|---|---|
| 90 and above | A+ | 10 |
| 80 to below 90 | A | 9 |
| 70 to below 80 | B+ | 8 |
| 60 to below 70 | B | 7 |
| 50 to below 60 | C | 6 |
| 33 to below 50 | D | 5 |
| Below 33 | F | 0 |

**Weighted score** = Mid × Mid weight + Final × Final weight

**Semester GPA** = simple average of the grade points of all subjects

## 🛠️ Tech Stack

- HTML5 and vanilla JavaScript
- Tailwind CSS (CDN)
- Chart.js (CDN)
- Inter font (Google Fonts)

## 🚀 Run Locally

No installation or build step is needed. An internet connection is required to load the CDN libraries.

```bash
git clone   https://github.com/suryarajput069/Semester-Grade-System-Average-Simulator.git
cd YOUR-REPO-NAME
```

Then open `index.html` in your browser.

## 📖 How to Use

1. Set the Mid/Final weightage.
2. Move the marks sliders for each subject.
3. Click **Set Current as Baseline**, then change marks to compare.
4. Click **Reset Defaults** to start again.

> Data is not saved. Refreshing the page restores the default subjects.

## 👤 Author

**Surya Rohila**
