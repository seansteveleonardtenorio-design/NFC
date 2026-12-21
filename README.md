# PersonaHub — Personal Profile Website

PersonaHub is a customizable **link-in-bio and personal hub** web app designed for gamers, creators, and everyday users who want a unique profile page instead of a generic template. It includes a live profile editor, instant desktop/mobile preview, privacy toggles, gaming ID cards with one-tap copy, social links, a music widget, and an admin moderation dashboard.

---

## Features

### Profile Customization
- **Visual Identity:** Upload a custom profile picture and banner/background image.
- **Profile Info:** Edit display name, `@username`, and personal bio.
- **Themes & Layouts:** Switch between theme presets, custom colors, and layout styles (Centered Card, Bento Grid, Split Banner).
- **Contact & Gaming IDs:** Add phone number, Gmail, **Mobile Legends ID**, and **CODM ID** with one-tap **Copy ID** buttons for visitors.
- **Social & Personal Links:** Display Instagram, Facebook, Spotify, and custom links with crisp inline SVG icons.
- **Music Player:** Built-in play/pause audio widget for profile music.

### Profile Management
- **Split-Screen Live Preview:** Edit on the left and see changes live on the right (with tabbed preview on mobile).
- **Draft & Save Workflow:** Changes stay in preview until saved (`localStorage` persistence in the prototype).
- **Link Organization:** Add, edit, reorder, and delete links easily.
- **Privacy Toggles:** Mark individual fields (like phone number or Gmail) as **Public** or **Hidden**.

### Admin & Moderation
- **Report Profile Modal:** Visitors can report inappropriate content directly from any public profile.
- **Admin Dashboard:** View summary stats, search and manage user accounts, and review/resolve reported content.

---

## Quick Start (Prototype)

1. Download or save `index.html` into a project folder.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).
3. Use the **Editor** panel to customize the profile, toggle visibility, and preview desktop/mobile views.
4. Click **Save Changes** to store your configuration locally in the browser (`localStorage`).
5. Open the **Admin Dashboard** view to inspect users and test the report queue.

---

## Project Structure

```text
personahub/
├── index.html   # Complete single-file prototype (HTML, CSS, JS, inline SVG icons)
└── README.md    # Project documentation
