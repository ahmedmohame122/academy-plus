# Academy Plus: front-end UI pages

Academy Plus (Plus Academy) is a vocational training academy in Cairo. This repository holds seven of the front-end pages built for it, exported from CodePen as standalone files so they can be opened straight in a browser.

- Live site: https://plus-ai.org/
- CodePen profile: https://codepen.io/Ahmed-m-Fawzy

## What is in here

Every file is self-contained: one HTML file with its CSS and JavaScript inlined. No build step, no framework, no CodePen dependency.

| File | Page |
| --- | --- |
| `home.html` | Marketing home page: announcement bar, navigation, hero with image and call-to-action buttons, partner logos strip, footer. The "About Plus Academy" block is an empty placeholder section, as it is in the original pen. |
| `admin-dashboard.html` | Admin dashboard: right-to-left sidebar navigation, KPI cards, revenue and customers charts (Chart.js), and a settings panel for theme, accent colour and dark mode. |
| `student-profile.html` | Student profile: student header with ID and contact details, section tabs, fee and attendance summary cards, notes feed, account statement. |
| `admissions.html` | Student registration form: four steps (identity, academic data, entry data, review) with photo upload and ID card preview. |
| `student-fees.html` | Student fees page: total, paid and remaining cards, transactions table, student data form, add-payment form, Excel report button. |
| `notifications.html` | Notification panel: success, error, warning, info, undo and loading states. |
| `departments.html` | Departments slider (Swiper) with a details card for the selected department. |

## Notes

- These are front-end UI builds. All data is mock and sample data. There is no backend, no database and no real student records. The forms do not submit anywhere.
- The interface is Arabic and right-to-left.
- The pages load a few public libraries from CDNs: Tailwind CSS (home), Chart.js and Font Awesome (dashboard and notifications), Remix Icons, Swiper, html2canvas and jsPDF (admissions), plus Google Fonts. An internet connection is needed for those, and for the placeholder images from placehold.co, pravatar.cc and Unsplash.
- Some image paths point to files that are not in this repository (`logos2.png`, `Logo 2.png`, `images/20.jpg` to `images/26.jpg`), so those images do not load. The department cards also link to pages that are not included.
- `departments.html` was published on CodePen as a section fragment without a page wrapper. It is wrapped here in a plain right-to-left HTML document.
- In `admin-dashboard.html` the pen's original `styles.css` link and `script.js` script tag are replaced with the inlined code from the pen's CSS and JS panels.

## How to open

Open any `.html` file in a browser: double-click it, or drag it into a browser window. Nothing to install.
