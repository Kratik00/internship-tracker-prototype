# Internship Tracker (Codeflow) — UI Prototype

## Project Overview
- **Description:** A static, responsive dashboard UI prototype for tracking internship applications, interviews, and offers. It presents a sidebar navigation, summary cards, a list of internships with status indicators, upcoming events, and a progress overview.
- **Built with:** Plain HTML (`index.html`) and CSS (`style.css`). Icons are provided via Font Awesome.

## Features
- **Sidebar:** Navigation links and a motivational card with a progress streak.
- **Top Bar:** Add button, notifications badge and profile image placeholder.
- **Summary Cards:** Totals for internships, applications, in-progress items, and offers.
- **Internship List:** Cards showing company/logo, role, status badge, date, and a visual status timeline.
- **Upcoming Events:** Compact event list with date boxes and indicators.
- **Progress Overview:** Circular progress visualization and quick stats.

## File Structure
- `index.html` : Main HTML file for the UI.
- `style.css` : All styles for the layout and components.
- Image assets referenced (not included): `profile.jpg`, `google.png`, `microsoft.png`, `amazon.jpg`, `shopify.webp`, `zomato.jpg`.

Note: If some images are missing, the browser will show broken image placeholders — replace them with your own logos in the project folder.

## How to Run
- Open the UI directly in a browser by double-clicking `index.html` or using your editor's "Open in Browser" feature.

- For a quick local HTTP server (recommended to avoid some browser file restrictions), run from the project root:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Styling & Assets
- The layout uses a two-column approach: a fixed-width sidebar (`250px`) and a flexible main content area.
- Icons: Font Awesome is linked in `index.html` via CDN. Keep an internet connection or replace icons with local SVGs.
- Fonts: System fonts (`Arial, sans-serif`) are used; change in `style.css` if you prefer custom fonts.
- Color palette: Dark navy sidebar, blue-green accents, and card shadows for depth.

## Customization Ideas / Next Steps
- Add JavaScript to make the dashboard dynamic: add internships, filters, sorting, and deletion.
- Persist data using `localStorage` or integrate a simple backend (Express, Flask) and a JSON-based API.
- Improve responsiveness: collapse sidebar on small screens, make card grid responsive, and add breakpoints.
- Accessibility: add `alt` attributes for images, focus outlines for interactive elements, and ARIA labels where needed.
- Theme support: extract colors into CSS variables for an easy light/dark theme toggle.

## Contribution
- Fork the repo, create a feature branch, and open a pull request describing your changes.
- If you add JS or backend code, include simple instructions and a `requirements.txt` or `package.json` as needed.

## License
- No license specified. Add a `LICENSE` file (for example, MIT) if you want to make the project open source.

---

If you want, I can:
- Add a minimal `script.js` to make the "+ Add Internships" button open a form, or
- Make the layout responsive for mobile widths, or
- Initialize a simple Git repo and commit the README for you.

Tell me which you'd like next.