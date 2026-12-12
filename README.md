# Sandeep Kumar — Personal & Research Website

Personal academic and creative portfolio hosted on GitHub Pages.

## Site Structure

* `index.html` — Homepage: academic background, research interests, recent updates, field note highlight, and contact links.
* `research.html` — Overview of research experiences in reverse chronological order, linking to individual project pages.
* `project-eaglenest.html` — Master's thesis project page (mixed-species bird flocks across an elevational gradient in Eaglenest Wildlife Sanctuary, Eastern Himalayas).
* `project-geospatial.html` — Summer 2024 project page at TIFR Hyderabad (environmental variability and land-use change).
* `project-behaviour.html` — Behavioural ecology project page at IISER Kolkata (colour preferences in free-ranging dogs).
* `publications.html` — Peer-reviewed publication (with DOI), thesis entry, and manuscripts in preparation.
* `field-notes.html` — Field notes and natural history writing (currently set to coming soon).
* `creative.html` — Curated photography and digital art with filter tabs, expandable sub-folders, and a lightbox viewer with previous/next arrow controls.
* `cv.html` — Embedded CV viewer and direct PDF download link.

## Design System

* **Palette:**
  * Paper: `#F5F2E9`
  * Forest: `#263E33`
  * Moss: `#829078`
  * Earth: `#A66D43`
  * Ink: `#262824`
* **Typography:**
  * `Betania Patmos` — Name only (`.nav-name` and hero name on `index.html`).
  * `Playfair Display` — Headings and titles.
  * `Source Serif 4` — Body copy and descriptions.
  * `DM Mono` — Navigation, labels, metadata, and buttons.

## What to Add, Update, or Remove

### 1. Replace Remaining `<!-- TODO -->` Placeholders
* **Permanent email & profiles:** Replace `YOUR_PERMANENT_EMAIL@example.com` across pages and add active profile links (such as ORCID, Google Scholar, or GitHub) where applicable.
* **Homepage (`index.html`):** Fill in verified dates and milestones under **Updates** and add landscape photographs to the hero slideshow.
* **Research & project pages (`research.html`, `project-eaglenest.html`, `project-geospatial.html`, `project-behaviour.html`):** Write your own project descriptions covering background, research questions, methods/approach, personal contribution, findings, and reflection.
* **Publications (`publications.html`):** Confirm exact BS-MS thesis details, and only uncomment or add manuscript entries once authorship and public sharing are confirmed with co-authors.
* **CV (`cv.html`):** Upload your current PDF (for example at `files/Sandeep_Kumar_CV.pdf`), update the "Last updated" label, and verify the download link works.

### 2. Remove or Archive Old Draft Files
* Remove or move unused draft files (such as `preview.html`, older `style.css` / `about.css` / `main.js` drafts, or outdated filenames like `project.html`, `anecdotes.html`, and `lens.html`) into a local archive folder outside the live site so there are no broken links or duplicate styles.

## Where to Insert Images (Landscape Framing)

Most image slots on the site use horizontal/landscape proportions (`4:3`, `16:10`, or `16:9`):

* **`index.html` (Hero slideshow):** Replace the `.sl1`–`.sl4` gradient backgrounds by adding `style="background-image: url('assets/img/...');"` on each `.slide` element.
* **`research.html`:** Replace `.img-1` through `.img-4` background gradients with `style="background-image: url('assets/img/...');"` on `.card-img`.
* **Project pages (`project-eaglenest.html`, `project-geospatial.html`, `project-behaviour.html`):** Add a landscape banner image via `style="background-image: url('assets/img/...');"` on `.project-hero`, and optionally uncomment `<figure class="proj-figure">` to include a landscape inline figure.
* **`creative.html`:** Place `.webp` or image files under `assets/img/...` and update `<img src="..." alt="..." loading="lazy" />` inside `.photo-item`.

## How to Add Sub-Folders & More Photos in `creative.html`

1. **Create a folder for the set** inside `assets/img/` (for example `assets/img/street/kolkata/` or `assets/img/wildlife/eaglenest/`), and place curated images there.
2. **Add a tab and panel inside `.subfolder-drawer`** for that chapter:
   * Add a `<button type="button" class="sub-tab" onclick="switchSubTab(this, 'your-panel-id')">Sub-folder Name</button>` inside `.subfolder-tabs`.
   * Add a matching `<div class="subfolder-panel" id="your-panel-id"><div class="subfolder-grid">...</div></div>` containing `.photo-item` cards with `<img src="..." alt="..." loading="lazy" />` and `<div class="photo-caption">...</div>`.
3. **Keep main previews concise:** Show a small row of highlights in `.preview-grid` and put deeper sets inside `.subfolder-drawer` so scrolling stays short. Hide empty sections/sub-folders until photos are ready.
