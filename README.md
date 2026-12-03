# Web-Development-Capstone
# Kinetic Estate — Responsive Real Estate Listing Platform

A static, responsive real estate showcase built with **HTML5** and **CSS3** (Flexbox and CSS Grid) for Web Dev I Lab Assignment 5.

## Theme & Implemented Sections
- **Theme:** Architectural & Adaptive-Reuse Real Estate Listing Platform
- **Header & Navigation:** Brand mark, skip-to-main-content link, and anchor navigation (`Residences`, `Spotlight`, `Advisors`, `Book Viewing`).
- **Hero Banner:** Asymmetric editorial intro with headline, tagline, action buttons, and featured architectural photograph.
- **Filter Strip:** Visual filter controls for district, listing type, price ceiling, and design-award filter.
- **Residences Grid & Sidebar (`<aside>`):** Multi-column CSS Grid property cards (including a full-width lead card) paired with a market metrics sidebar.
- **Case Study Spotlight:** Multi-image architectural gallery and project highlights.
- **Senior Advisors:** Three-column advisor cards with portraits, roles, and specialties.
- **Inquiry Form & Footer:** Accessible inquiry form with `<label>` elements and `required` fields, plus a dark footer with SVG icons and copyright notice.

## Layout & Breakpoints
- **Layout Techniques:** CSS Custom Properties (`:root`), Flexbox for header/navigation/footer alignment, CSS Grid for hero, filter controls, property/advisor cards, and sidebar layouts, plus a `@keyframes` entrance animation.
- **Breakpoints:**
  - Desktop (`>= 1024px` / `max-width: 1024px` transition)
  - Tablet (`max-width: 768px`) — stacks header items and shifts multi-column grids to single-column
  - Mobile (`max-width: 480px`) — tightens form, gallery, and card padding for small viewports

## Running Locally
1. Clone or download the repository (`capstone-<StudentName>-lab5`).
2. Open `index.html` directly in any modern web browser (or serve the folder with a local static server such as VS Code Live Server).
