# Novel Study Flipbook — developer handoff

## What this is
A self-contained web page. `index.html` is the whole flipbook: 31 pages, page-turn
animation, contents drawer, in-page popups for lesson videos and assignments.
No build step, no npm, no framework install.

## How to deploy
Upload this whole folder, keeping the structure, and serve it over HTTP.

    index.html
    support.js
    lessons.csv
    page-text.csv
    teachers.csv
    images.csv
    assets/...
    ds/...

Then either link to `index.html` directly, or embed it in an existing page:

    <iframe src="/novel-study/index.html"
            style="width:100%; height:100vh; border:0"
            title="Independent Novel Study"></iframe>

Notes:
- Must be served over HTTP(S), not opened as a `file://` path — the page fetches
  the four CSV files at load.
- Needs internet access for Google Fonts (Poppins, Cinzel), the React runtime,
  and the embedded YouTube lesson videos.
- Nothing is written to a server. Each student's current page and saved teacher are
  kept in their own browser's `localStorage`.

## GitHub Pages
This folder is Pages-ready as-is. Upload its contents at the repository root, then
Settings → Pages → deploy from `main` / `/ (root)`. No `.nojekyll` file is needed —
no folder name starts with an underscore.

## Where the content lives
All copy, links, and photos are data, not markup:

| File | Controls |
|---|---|
| `lessons.csv` | one row per lesson page — label, section, title, standards, mini-lesson line, summary, video URL, photo. Adding or deleting a row adds or deletes a page. |
| `page-text.csv` | every other string in the workbook (cover, guide page, step headings, footers, popups). |
| `teachers.csv` | teacher names, courses, and course links. |
| `images.csv` | cover, section-divider, and final-page photos, plus the logo and decorative branches. |

The staff editor can maintain these in Excel or Google Sheets and re-upload them —
no code change needed.

## Optional: live content from Google Sheets
Near the top of `index.html` there is one line:

    const SHEETS = { lessons: "", teachers: "", text: "", images: "" };

Publish each sheet in Google Sheets (File → Share → Publish to web → CSV) and paste
the resulting links in. The page then reads content from those sheets at load time
and ignores the local CSVs.

## Known third-party limits
- Snorkl (`student.snorkl.app`) sends `X-Frame-Options`, so it cannot be embedded.
  The assignment popup deliberately opens it in a new tab.
- YouTube videos play in-page, but a video whose owner disabled embedding will show
  "Watch on YouTube" instead; each popup carries a new-tab fallback link.
