# Week 2: Style It with CSS — Responsive Animated Portfolio

**Web Development Winter Internship — YuvaIntern**  
**Intern:** Vivek Kumar Singh  
**Task:** Week 2 — Style It with CSS

## Overview

An external CSS3 stylesheet (`style.css`) and Google Fonts (`Poppins` + `Inter`) transform the semantic HTML5 portfolio (`index.html`) into a colourful, animated, mobile-friendly portfolio across desktop and mobile devices.

- **Colour Scheme & Illustrations:** Midnight Navy (`#0b1120`), Indigo (`#1e1b4b`), Violet (`#7c3aed`), Electric Cyan (`#06b6d4`), Coral Orange (`#f97316`), and Pink (`#ec4899`), paired with custom 3D developer workspace (`images/workspace-banner.png`) and contact (`images/contact-illustration.png`) illustrations.
- **Google Fonts:** `Poppins` (`600, 700, 800`) for headings, navigation, stats, and buttons paired with `Inter` (`400, 500, 600`) for body copy and form fields.
- **CSS Animations & Hover Effects:** `@keyframes` (`gradientShift`, `floatSlow`, `pulseDot`, `glowRing`, `fadeUp`), shimmer gradient CTA buttons, interactive skill cards, and project card lift + image zoom.
- **Expanded Contact Hub:** Split 2-column Contact section pairing an animated gradient info panel (email, location, availability, response time, quick links) with a 5-field responsive contact form.
- **Layout & Responsiveness:** CSS Grid (`repeat(3, 1fr)`) places all 3 project cards side by side on laptops, while media queries (`900px`, `768px`, `420px`) stack project cards, skills, about, and contact columns to `1fr` on phones with `0px` horizontal overflow.
- **Chrome DevTools Verification:** Tested on desktop (`1280×800`), two phone sizes (`iPhone SE 375×667` and `Pixel 7 412×915`), plus a `360×740` compact Android stress check.

## Browser Preview

![Portfolio Desktop View in Google Chrome](screenshots/desktop-view.png)

### Responsive Screenshots

- `screenshots/desktop-view.png` — Desktop (`1280×800`) full-page screenshot
- `screenshots/mobile-iphone-se-375-top.png` — iPhone SE (`375×667`) animated hero & navigation
- `screenshots/mobile-iphone-se-375-projects.png` — iPhone SE (`375×667`) stacked project cards
- `screenshots/mobile-pixel7-412-contact.png` — Pixel 7 (`412×915`) colourful Contact hub

## Project Files

- `index.html` — Semantic HTML5 portfolio linked to Google Fonts (`Poppins`, `Inter`) and `style.css`
- `style.css` — External CSS3 stylesheet with colour tokens, Flexbox/Grid layouts, animations, and responsive media queries
- `images/` — Profile portrait, 3 project mockups, and custom workspace & contact illustrations
- `screenshots/` — Week 2 desktop & Chrome DevTools mobile screenshots
- `Week2_CSS_Styling_Report.docx` & `Week2_CSS_Styling_Report.pdf` — Week 2 3-page submission report with complete `style.css` code, desktop screenshot, and Chrome DevTools mobile screenshots
