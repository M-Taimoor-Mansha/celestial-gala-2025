# ✨ The Celestial Gala 2025

An immersive, multi-page luxury event invitation website built with **HTML5, CSS3, Tailwind CSS, and Vanilla JavaScript**.

**The Celestial Gala** transforms a traditional event invitation into an interactive digital experience. Designed around a luxurious midnight-sky aesthetic, the website features an animated starfield, shooting meteors, a live countdown, ambient synthesized audio, an event itinerary, venue and dress-code information, a filterable visual gallery, and an interactive RSVP experience that generates a personalized VIP pass.

The project is a front-end demonstration and fictional event concept, created to explore modern web design, animation, browser APIs, and interactive user experiences.

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat&logo=tailwind-css&logoColor=white)

---

## Table of Contents

- [Overview](#overview)
- [Project Information](#project-information)
- [Project Highlights](#project-highlights)
- [Website Pages](#website-pages)
- [Features](#features)
- [Interactive Functionality](#interactive-functionality)
- [RSVP and VIP Pass System](#rsvp-and-vip-pass-system)
- [Technology Stack](#technology-stack)
- [Project Architecture](#project-architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [How to Use](#how-to-use)
- [Design System](#design-system)
- [Animations and Visual Effects](#animations-and-visual-effects)
- [Responsive Design](#responsive-design)
- [Browser APIs](#browser-apis)
- [External Resources](#external-resources)
- [Customization](#customization)
- [Deployment](#deployment)
- [Current Scope and Limitations](#current-scope-and-limitations)
- [Future Enhancements](#future-enhancements)
- [Troubleshooting](#troubleshooting)
- [License](#license)
- [Author](#author)

---

## Overview

The Celestial Gala 2025 is a fictional luxury evening event concept presented through a polished multi-page website.

The visual direction combines deep midnight colors, elegant gold accents, glowing stars, glassmorphism, cinematic typography, and subtle motion effects to create an exclusive event invitation experience.

Visitors can explore the event, review its planned schedule, learn about the venue and dress code, browse an image gallery, and complete an RSVP form.

The project is implemented with native web technologies and does not require a JavaScript framework, package manager, build pipeline, backend, or database.

## Project Information

| Property | Details |
|---|---|
| Project name | The Celestial Gala 2025 |
| Repository | [celestial-gala-2025](https://github.com/M-Taimoor-Mansha/celestial-gala-2025) |
| Project type | Multi-page event invitation website |
| Architecture | Static front-end |
| Markup | HTML5 |
| Styling | CSS3 and Tailwind CSS |
| Programming language | Vanilla JavaScript (ES6+) |
| Animation | CSS animations, Canvas API, and Intersection Observer |
| Audio | Web Audio API |
| RSVP storage | Browser LocalStorage |
| QR-style ticket graphic | Custom Canvas drawing, decorative only |
| Backend / Database | Not included |
| Build system | Not required |
| License | MIT |

## Project Highlights

- **Immersive celestial atmosphere:** Animated stars, shooting meteors, glowing effects, and a dark cosmic background.
- **Luxury visual identity:** Midnight navy, gold gradients, elegant typography, and glassmorphic components.
- **Multi-page experience:** Dedicated Home, Schedule, Venue, Gallery, and RSVP pages.
- **Live countdown:** Days, hours, minutes, and seconds until the configured gala date.
- **Ambient audio:** A synthesized celestial soundscape generated through the Web Audio API.
- **Interactive navigation:** Sticky header, active page highlighting, and mobile navigation menu.
- **Scroll animations:** Elements reveal smoothly as visitors scroll through the pages.
- **Event itinerary:** A visual timeline covering the evening's planned activities.
- **Venue information:** Venue presentation, dress code guidance, accommodation suggestions, and transport information.
- **Filterable gallery:** Browse visual categories and open images in a lightbox.
- **Interactive RSVP:** Collect guest details and preferences directly in the browser.
- **Personalized VIP pass:** Generate a ticket-style confirmation with a unique reference ID.
- **Confetti celebration:** Animated particles appear after a successful local RSVP submission.
- **Responsive layouts:** Designed for desktop, laptop, tablet, and mobile screens.

---

## Website Pages

The website is organized into five main pages with shared branding, navigation, styling, and JavaScript functionality.

### 1. Home Page

**File:** index.html

The homepage introduces visitors to The Celestial Gala 2025 and presents the main event highlights.

**Main sections:**

- Celestial Gala branding and navigation.
- Animated starfield background and shooting meteor effects.
- Invitation headline and introductory description.
- Live event countdown.
- Confirm Attendance and View Evening Agenda buttons.
- Live Symphony highlight.
- Deep-Space Stargazing highlight.
- Gastronomic Journey highlight.
- Footer navigation.

The homepage establishes the event's visual identity and encourages visitors to explore the remaining pages or complete an RSVP.

### 2. Schedule Page

**File:** schedule.html

The Schedule page presents the event's program through a visual timeline.

The agenda includes:

1. **Red Carpet & Starlight Cocktail:** Guest arrival and reception.
2. **Opening Keynote & Celestial Address:** Opening remarks and event introduction.
3. **5-Course Michelin Gala Banquet:** The formal dining experience.
4. **Symphony & Deep-Space Observation:** Live orchestral performance and astronomical viewing.
5. **Stellar Excellence Awards & After Party:** Recognition ceremony and evening celebration.

The timeline uses a central vertical line on desktop layouts and adapts to a single-column presentation on smaller screens.

### 3. Venue Page

**File:** venue.html

The Venue page presents the fictional event setting and practical information for attendees.

**Sections include:**

- The Starlight Observatory.
- A Glass Celestial Sanctuary.
- Formal Evening Dress Code.
- Black Tie / Formal Tuxedo guidance.
- Floor-Length Gala Gown guidance.
- Recommended Accommodations.
- The Taj Mahal Palace, Mumbai.
- The Oberoi, Mumbai.
- Transportation information.

The page uses the same celestial design language as the homepage.

**Note:** The gala and its venue presentation are a fictional event concept. Hotel and accommodation references are informational design content, not confirmed event partnerships or reservations.

### 4. Gallery Page

**File:** gallery.html

The Gallery page provides an image-focused presentation of the event concept.

Its visual themes include:

- The Observatory Atrium.
- Deep Space Telescope Deck.
- Candlelit Gala Banquet.
- Milky Way Dome Theater.
- Champagne Celebration.
- Constellation Illuminations.

**Gallery functionality:**

- Category filter buttons.
- Dynamic visibility of matching gallery items.
- Active filter styling.
- Image hover zoom.
- Image overlay with titles.
- Click-to-open lightbox.
- Full-size image presentation.
- Lightbox dismissal by clicking the background.

### 5. RSVP Page

**File:** rsvp.html

The RSVP page allows visitors to enter their details and generate a personalized event pass.

**Form fields include:**

| Field | Purpose |
|---|---|
| Guest name | Name printed on the VIP pass |
| Email address | Guest contact information |
| Additional guests | Select the number of accompanying guests |
| Dietary preference | Select a dining preference |
| Symphony request | Optional music or performance request |

Available guest-count choices include solo attendance, one additional guest, and an executive party with two additional guests.

Dietary options include Michelin Chef's Choice, Gourmet Vegetarian, Plant-Based Celestial Tasting, and Gluten-Free Fine Dining.

After submission, JavaScript validates the required fields, creates a ticket reference, saves RSVP data in LocalStorage, displays a personalized VIP pass, and triggers a confetti animation.

**Important:** This is a browser-side demonstration. It does not transmit reservations to an event organizer or create a verified admission record.

---

## Features

### 1. Animated Starfield

The starfield is drawn using an HTML Canvas element.

The JavaScript implementation generates stars with randomized positions, radius, opacity, twinkling speed, and display color.

The stars continuously change opacity, creating a subtle twinkling effect. The palette includes white, gold, and purple stars.

The canvas resizes when the browser window changes dimensions, and the star positions are regenerated to fit the updated viewport.

### 2. Shooting Meteor Effects

The starfield animation also generates shooting meteors.

Each meteor receives a starting position, trail length, movement speed, opacity, and diagonal movement angle.

A gradient trail is drawn on the canvas, and the meteor gradually moves across the screen while fading out. The animation limits the number of active meteors to avoid excessive visual clutter.

### 3. Mouse Parallax Effect

The starfield responds to mouse movement.

The application tracks the cursor position and applies small position offsets to stars based on their radius. This creates a subtle depth effect.

### 4. Live Countdown Timer

The homepage displays four countdown units: Days, Hours, Minutes, and Seconds.

The timer updates every second.

The configured target is **November 22, 2025 at 7:00 PM**. For preview purposes, if that target date has passed, the script switches the countdown target to **November 22, 2026 at 7:00 PM**.

The target is currently hardcoded in script.js.

### 5. Sticky Header and Active Navigation

The navigation header remains fixed at the top of the viewport.

When the visitor scrolls more than 50 pixels, the scrolled class is applied. This changes the header background and shadow.

The script also checks the current page pathname and highlights the corresponding navigation link.

### 6. Mobile Navigation Menu

On smaller screens, the desktop navigation is replaced by a menu toggle button.

Clicking the button toggles the mobile-open class on the navigation list. The menu appears as a full-width dropdown beneath the header.

### 7. Scroll Reveal Animations

The project uses the browser's Intersection Observer API to reveal elements as they enter the viewport.

Elements marked with the fade-in-up class begin with reduced opacity and a downward offset. When they become visible, the visible class is added and CSS transitions reveal them.

### 8. Synthesized Ambient Audio

The audio control generates ambient sound directly in the browser using the Web Audio API.

The implementation uses AudioContext, OscillatorNode, GainNode, and low-frequency oscillator modulation.

A group of sine-wave oscillators creates a soft Cmaj9-inspired tonal atmosphere. The sound is generated programmatically rather than loaded from an external audio file.

Visitors can toggle the sound using the audio control in the header.

**Browser note:** Audio playback requires user interaction because modern browsers generally restrict automatic audio playback.

### 9. Glassmorphic Cards

The website uses translucent cards with blurred backgrounds, gold borders, rounded corners, subtle inner highlights, deep shadows, hover elevation, and animated light-sweep effects.

### 10. Filterable Image Gallery

The Gallery page uses category buttons to filter image cards.

When a filter is selected:

1. Existing active button styles are reset.
2. The selected button receives active styling.
3. The selected category is read from its data-filter attribute.
4. Gallery items are checked against their data-category attribute.
5. Matching items remain visible.
6. Non-matching items are hidden.

The All filter restores the complete gallery.

### 11. Image Lightbox

Clicking a gallery item opens a lightbox overlay containing the selected image, image title, close button, and a dark blurred backdrop.

Clicking outside the image content closes the lightbox.

### 12. RSVP Validation

The RSVP handler checks that the guest name and email fields contain values before continuing. The email field also uses the browser's native email input validation.

After validation, the application creates an RSVP data object containing guest details, ticket ID, and submission date.

### 13. VIP Pass Generation

A ticket-style modal is generated after a successful RSVP submission.

The displayed pass includes:

- Guest name.
- Ticket reference.
- Guest count.
- Formal VIP label.
- Event date and time.
- Venue name.
- Decorative QR-style graphic.
- Print VIP Pass action.
- Close action.

The ticket is created dynamically using JavaScript and displayed without navigating away from the page.

### 14. Confetti Animation

After the RSVP is saved, a confetti effect is triggered.

The animation creates 150 particles with randomized positions, velocities, sizes, colors, rotations, rotation speeds, and opacity.

Gravity is applied to the particles, and their opacity decreases until the animation finishes.

### 15. Print VIP Pass

The generated VIP pass includes a Print VIP Pass button that calls the browser's window.print() function.

The browser's print interface allows the visitor to print or save the displayed content as a PDF. The printed layout depends on the browser and device.

---

## Interactive Functionality

The core interactive functionality is organized in script.js.

The application initializes its features after the document has loaded.

### Initialization

~~~javascript
document.addEventListener('DOMContentLoaded', () => {
  initStarfield();
  initHeaderAndNav();
  initCountdown();
  initScrollAnimations();
  initAudioPlayer();
  initRSVPForm();
  initGallery();
});
~~~

Each function checks for relevant page elements before performing page-specific work. This allows the same JavaScript file to be shared across all five pages.

### JavaScript function reference

| Function | Responsibility |
|---|---|
| initStarfield() | Creates and animates stars and meteors |
| initHeaderAndNav() | Handles sticky header, active links, and mobile menu |
| initCountdown() | Calculates and updates the event countdown |
| initScrollAnimations() | Observes and reveals animated page elements |
| initAudioPlayer() | Controls synthesized ambient audio |
| initRSVPForm() | Validates and processes RSVP submissions |
| renderVIPTicket(data) | Creates the personalized VIP pass modal |
| drawQRCode(id) | Draws a decorative QR-style canvas pattern |
| triggerConfetti() | Creates and animates confetti particles |
| initGallery() | Handles gallery filtering and image click events |
| openLightbox(src, title) | Displays a selected image in the lightbox |

---

## RSVP and VIP Pass System

The RSVP workflow is one of the main interactive features of the project.

### Submission workflow

~~~text
Visitor opens RSVP page
          |
          v
   Enters guest details
          |
          v
    Submits RSVP form
          |
          v
  Validate required fields
          |
          v
 Generate ticket reference
          |
          v
  Create RSVP data object
          |
          v
 Save data in LocalStorage
          |
          v
  Generate VIP pass modal
          |
          v
    Draw decorative
     QR-style graphic
          |
          v
   Trigger confetti effect
          |
          v
  Visitor can print the pass
~~~

### Stored RSVP data

The application stores an object under the LocalStorage key:

~~~text
gala_rsvp
~~~

The saved object contains:

~~~javascript
{
  name,
  email,
  guests,
  dietary,
  song,
  ticketId,
  date
}
~~~

The browser stores this data locally on the device.

### Important limitations

The current RSVP implementation is intended for demonstration purposes.

- RSVP data is not submitted to a server.
- There is no shared guest database.
- Event organizers cannot view submissions remotely.
- Data is stored only in the visitor's browser storage.
- Clearing browser storage can remove the saved RSVP.
- The ticket ID is randomly generated and is not verified by a ticketing system.
- The QR-style graphic is generated with random canvas rectangles. It is not a standards-compliant QR code and cannot be scanned for entry.
- The generated pass does not guarantee admission to a real event.

For a real event booking system, the RSVP workflow would need a secure backend, persistent database, server-side validation, unique ticket issuance, and actual QR code generation and verification.

---

## Technology Stack

| Technology | Usage |
|---|---|
| HTML5 | Multi-page structure and semantic markup |
| CSS3 | Custom design system, transitions, keyframes, responsive styling |
| Tailwind CSS | Utility classes for layout, spacing, typography, and responsive components |
| Vanilla JavaScript (ES6+) | Interactive behavior and DOM manipulation |
| Canvas API | Starfield, meteors, confetti, and decorative ticket graphic |
| Web Audio API | Programmatically generated ambient sound |
| Intersection Observer API | Scroll-triggered reveal animations |
| LocalStorage API | Local RSVP data persistence |
| Google Fonts | Cinzel, Great Vibes, Montserrat, and Playfair Display |
| Git and GitHub | Version control and source hosting |

### Tailwind CSS

The pages load Tailwind CSS through its CDN script:

~~~html
<script src="https://cdn.tailwindcss.com"></script>
~~~

The project combines Tailwind utility classes with custom CSS in styles.css.

### Google Fonts

The stylesheet imports four font families:

| Font | Usage |
|---|---|
| Cinzel | Luxury headings and brand typography |
| Great Vibes | Decorative invitation subtitle typography |
| Montserrat | Main body text and interface typography |
| Playfair Display | Additional editorial serif typography |

---

## Project Architecture

The website uses a shared front-end architecture.

~~~text
                     Visitor
                        |
                        v
                HTML Page Selection
                        |
       +----------------+----------------+
       |                |                |
       v                v                v
   index.html       schedule.html     venue.html
       |                |                |
       +----------------+----------------+
                        |
              +---------+---------+
              |                   |
              v                   v
          gallery.html         rsvp.html
              |                   |
              +---------+---------+
                        |
                        v
                    styles.css
                        |
                        v
                    script.js
                        |
        +---------------+----------------+
        |               |                |
        v               v                v
     Canvas          Browser APIs     DOM Events
   Animations        Audio/Storage    UI Interactions
        |               |                |
        +---------------+----------------+
                        |
                        v
                Interactive Website
~~~

### Shared JavaScript design

All pages load the same script.js file. Initialization functions query for page-specific elements before executing their functionality.

For example:

- The countdown only initializes when countdown elements exist.
- The RSVP form only initializes when gala-rsvp-form exists.
- Gallery filtering only runs when gallery filter buttons are present.
- Audio controls only initialize when the audio toggle exists.

This keeps the implementation simple and avoids requiring separate JavaScript bundles for each page.

---

## Project Structure

~~~text
celestial-gala-2025/
│
├── index.html
├── schedule.html
├── venue.html
├── gallery.html
├── rsvp.html
│
├── styles.css
├── script.js
│
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── LICENSE
└── README.md
~~~

### File descriptions

| File | Responsibility |
|---|---|
| index.html | Main event invitation and homepage |
| schedule.html | Event itinerary and timeline |
| venue.html | Venue, dress code, accommodation, and transport information |
| gallery.html | Image gallery, category filters, and lightbox interface |
| rsvp.html | Guest registration form and VIP pass interface |
| styles.css | Shared visual design, animations, responsive styling, and component styles |
| script.js | Shared JavaScript functionality for all pages |
| assets/ | Project asset directory for images, icons, and fonts where used |
| LICENSE | MIT License |
| README.md | Project documentation |

---

## Getting Started

### Requirements

- A modern web browser.
- An internet connection for Tailwind CSS CDN and Google Fonts.
- Git (optional).
- Visual Studio Code or another code editor (optional).

The current project does not require Node.js, npm, a JavaScript framework, a database, a backend server, or a production build command.

### 1. Clone the repository

~~~bash
git clone https://github.com/M-Taimoor-Mansha/celestial-gala-2025.git
~~~

### 2. Navigate into the project directory

~~~bash
cd celestial-gala-2025
~~~

### 3. Open the website

**Option A: Open directly**

Open index.html in your preferred modern browser.

**Option B: Visual Studio Code Live Server**

1. Open the project folder in Visual Studio Code.
2. Install the Live Server extension if necessary.
3. Open index.html.
4. Right-click inside the editor.
5. Select **Open with Live Server**.

**Option C: Python local server**

Run:

~~~bash
python -m http.server 5500
~~~

Then visit:

~~~text
http://localhost:5500
~~~

Other pages can be opened using their corresponding filenames:

- http://localhost:5500/schedule.html
- http://localhost:5500/venue.html
- http://localhost:5500/gallery.html
- http://localhost:5500/rsvp.html

---

## How to Use

### Explore the event

Open the homepage to view the invitation, countdown, event highlights, and navigation.

### Review the agenda

Select Schedule to explore the event timeline and planned activities.

### Explore the venue

Select Venue to view the event setting, dress code, accommodation suggestions, and transportation information.

### Browse the gallery

1. Open the Gallery page.
2. Select a category filter.
3. Browse the matching images.
4. Click an image to open the lightbox.
5. Close the lightbox using its close control or by clicking the background.

### Control ambient audio

Use the circular audio control in the header to start or stop the synthesized ambient sound. Audio starts only after a visitor interacts with the control.

### Submit an RSVP

1. Open the RSVP page.
2. Enter your name.
3. Enter a valid email address.
4. Select the number of additional guests.
5. Choose a dietary preference.
6. Optionally enter a symphony request.
7. Submit the form.
8. View the generated VIP pass.
9. Print the pass if desired.

The current RSVP information is saved in the browser's LocalStorage.

---

## Design System

The design is built around a luxurious celestial theme.

### Visual direction

The interface takes inspiration from star-filled night skies, luxury gala invitations, astronomical observatories, gold and dark-navy event branding, glassmorphism, elegant serif typography, subtle purple atmospheric lighting, and cinematic visual transitions.

### Color palette

The primary color tokens are defined in the :root section of styles.css.

| Token | Value | Purpose |
|---|---|---|
| --bg-dark | #050510 | Main background |
| --bg-deep | #0a0a20 | Deeper background surface |
| --bg-card | rgba(13, 13, 35, 0.75) | Glass card background |
| --gold-primary | #d4af37 | Main gold accent |
| --gold-light | #f3e5ab | Light gold typography |
| --gold-dark | #aa7c11 | Dark gold accent |
| --text-main | #f0f3ff | Primary text |
| --text-muted | #9aa0c0 | Supporting text |
| --border-gold | rgba(212, 175, 55, 0.3) | Standard gold borders |
| --purple-glow | rgba(120, 50, 255, 0.25) | Atmospheric purple glow |

The gold gradient is defined using:

~~~css
--gold-gradient: linear-gradient(
  135deg,
  #ffe58f 0%,
  #d4af37 50%,
  #996515 100%
);
~~~

### Typography

The website uses Cinzel, Great Vibes, Montserrat, and Playfair Display to create contrast between decorative invitation elements, luxury headings, and readable interface text.

### Component styling

Reusable styling patterns include:

- .glass-card
- .btn-gold-primary
- .btn-gold-outline
- .gold-text
- .gold-gradient-text
- .shimmer-text
- .fade-in-up
- .timeline
- .timeline-item
- .gallery-item
- .lightbox-modal
- .custom-input
- .custom-select

---

## Animations and Visual Effects

The project combines CSS animations and JavaScript-driven Canvas animations.

| Effect | Implementation |
|---|---|
| Twinkling stars | Canvas API |
| Shooting meteors | Canvas API |
| Mouse parallax | Mouse events and Canvas API |
| Logo glow | CSS keyframes |
| Shimmering title | CSS background-position animation |
| Floating elements | CSS keyframes |
| Scroll reveal | Intersection Observer and CSS transitions |
| Glass card hover | CSS transitions |
| Gallery image zoom | CSS transforms |
| Lightbox appearance | CSS opacity transition |
| Confetti explosion | Canvas API and requestAnimationFrame |
| Ambient sound | Web Audio API |

### Performance considerations

The starfield uses an animation loop with requestAnimationFrame().

The star count is calculated based on the viewport area, and the animation recreates the star collection when the window is resized.

For production use, consider adding reduced-motion support, pausing background animation when the page is not visible, and optimizing the number of particles for low-powered devices.

---

## Responsive Design

The website uses Tailwind CSS responsive utilities and custom CSS media queries.

The main custom responsive breakpoint is:

~~~css
@media (max-width: 900px) {
  /* Mobile and tablet adjustments */
}
~~~

### Responsive behavior

| Component | Desktop | Smaller screens |
|---|---|---|
| Navigation | Horizontal navigation links | Collapsible dropdown menu |
| Hero title | Large luxury typography | Reduced heading size |
| Countdown | Four columns | Two columns |
| Event timeline | Alternating two-sided timeline | Single-column timeline |
| VIP ticket | Horizontal ticket layout | Vertical ticket layout |
| Ticket sidebar | Right-side panel | Full-width lower panel |
| Gallery | Responsive card grid | Fewer columns as space decreases |
| Footer links | Horizontal layout | Adapted to available width |

The layout is intended to work across desktop, laptop, tablet, and mobile viewport sizes.

---

## Browser APIs

The project uses several native browser APIs.

### Canvas API

Used for starfield rendering, meteor trails, confetti particles, and decorative QR-style ticket artwork.

### Web Audio API

Used to generate the ambient soundscape through oscillators, gain control, and frequency modulation.

### Intersection Observer API

Used to detect when animated content enters the viewport and reveal it.

### LocalStorage API

Used to save the most recent RSVP submission locally in the browser.

### DOM API

Used for navigation interaction, countdown updates, gallery filtering, lightbox creation, VIP pass generation, form handling, and class manipulation.

### requestAnimationFrame()

Used to render smooth Canvas animations for stars, meteors, and confetti.

---

## External Resources

The project uses a small number of external resources.

| Resource | Purpose |
|---|---|
| Tailwind CSS CDN | Utility-first styling |
| Google Fonts | Custom typography |

The ambient audio is generated programmatically and does not depend on an external audio file.

The current application does not use an external JavaScript framework or third-party backend service.

**Internet requirement:** Tailwind CSS and Google Fonts require an internet connection unless they are downloaded and hosted locally.

---

## Customization

### Change the event name

Search for The Celestial Gala and update the relevant branding and page titles across the HTML files.

### Change the event date

Open script.js and locate initCountdown().

The current date configuration is:

~~~javascript
let eventDate = new Date('November 22, 2025 19:00:00').getTime();

if (now > eventDate) {
  eventDate = new Date('November 22, 2026 19:00:00').getTime();
}
~~~

Update both dates to your desired event schedule.

Also update the date displayed in the generated VIP ticket inside renderVIPTicket().

For a real event, use a clearly defined timezone instead of relying on the visitor's local browser timezone.

### Change the venue

Update venue references in index.html, venue.html, and script.js. The generated VIP pass currently displays Starlight Observatory.

### Change the color palette

Open styles.css and modify the CSS custom properties in :root.

~~~css
:root {
  --bg-dark: #050510;
  --gold-primary: #d4af37;
  --gold-light: #f3e5ab;
  --text-main: #f0f3ff;
  --text-muted: #9aa0c0;
}
~~~

Changing these tokens will update many shared visual components.

### Change typography

Modify the Google Fonts import at the top of styles.css. Then update --font-serif, --font-fancy, and --font-body.

### Change the ambient sound

In script.js, locate startAmbientAudio() inside initAudioPlayer().

The oscillator frequencies are defined in:

~~~javascript
const freqs = [130.81, 196.00, 246.94, 293.66, 392.00];
~~~

These values define the tones used in the synthesized ambient chord. You can adjust the frequencies, oscillator types, gain level, and modulation to create a different original soundscape.

### Change the event schedule

Open schedule.html and edit the timeline entries, activity names, times, and descriptions.

### Update venue and dress-code information

Open venue.html and modify the venue description, accommodation references, dress-code guidance, and transport information.

### Add gallery images

Open gallery.html. Add gallery items using the existing .gallery-item structure and assign an appropriate data-category.

Make sure the filter buttons use matching category values in their data-filter attributes.

### Customize RSVP fields

Open rsvp.html to update the form fields.

If you add, remove, or rename fields, update the corresponding element lookups in initRSVPForm() in script.js.

### Change the VIP ticket design

The ticket markup is generated inside renderVIPTicket(data) in script.js.

You can modify the ticket layout, guest information, event details, and print button.

The decorative QR-style graphic is drawn by drawQRCode(id).

For a real ticketing workflow, replace that function with a standards-compliant QR code generator and verify ticket IDs on a backend.

---

## Deployment

The Celestial Gala is a static website and can be deployed to any hosting platform that serves HTML, CSS, and JavaScript.

### GitHub Pages

1. Open the repository on GitHub.
2. Navigate to **Settings**.
3. Select **Pages**.
4. Choose the main branch.
5. Select the repository root directory.
6. Save the configuration.
7. Wait for GitHub Pages to publish the website.

### Vercel

1. Sign in to Vercel.
2. Import the GitHub repository.
3. Set the project root directory to the repository root.
4. No build command is required for the current static implementation.
5. Deploy the project.

### Netlify

1. Import the GitHub repository.
2. Set the publish directory to the repository root.
3. Leave the build command empty.
4. Deploy the website.

### Deployment checklist

Before publishing, verify that all five HTML pages are included, styles.css and script.js are in the repository root, asset paths are correct, navigation links point to existing pages, Tailwind CSS and Google Fonts load successfully, the countdown displays the intended date, RSVP works in the target browser, LocalStorage is available, audio works after user interaction, gallery images load correctly, and the layout works on mobile and desktop.

---

## Current Scope and Limitations

This project is a front-end event invitation demonstration, not a complete event management or ticketing platform.

| Feature | Current status |
|---|---|
| Multi-page event website | Implemented |
| Home page | Implemented |
| Schedule page | Implemented |
| Venue page | Implemented |
| Gallery page | Implemented |
| RSVP page | Implemented |
| Animated starfield | Implemented |
| Shooting meteors | Implemented |
| Mouse parallax | Implemented |
| Sticky navigation | Implemented |
| Active navigation highlighting | Implemented |
| Mobile navigation dropdown | Implemented |
| Countdown timer | Implemented with hardcoded date logic |
| Scroll reveal animations | Implemented |
| Synthesized ambient audio | Implemented |
| Event timeline | Implemented |
| Gallery category filters | Implemented |
| Image lightbox | Implemented |
| RSVP form validation | Basic client-side validation |
| Local RSVP persistence | Implemented using LocalStorage |
| Personalized VIP pass | Implemented |
| Decorative QR-style graphic | Implemented, not a real QR code |
| Confetti animation | Implemented |
| Print pass action | Uses browser print dialog |
| Backend reservation processing | Not implemented |
| Central guest database | Not implemented |
| Email confirmation | Not implemented |
| Real ticket verification | Not implemented |
| Scannable QR tickets | Not implemented |
| Payment processing | Not implemented |
| Admin dashboard | Not implemented |
| Authentication | Not implemented |

### Important production considerations

**RSVP privacy:** Guest names, email addresses, and preferences are stored in browser LocalStorage. This is not suitable for managing real event registrations or sensitive guest information.

**Ticket security:** The ticket reference is generated in the browser and is not validated by a server.

**QR graphic:** The ticket's QR-style pattern is decorative and cannot be used for entry verification.

**Event countdown:** The date is hardcoded, and the fallback year is manually configured. It is not an automatically recurring event scheduler.

**Event information:** The event, venue presentation, itinerary, and associated content are part of a fictional website concept. They should not be interpreted as a real event announcement or confirmed booking.

**Audio:** Browser restrictions may prevent audio from starting until the visitor interacts with the audio control.

---

## Future Enhancements

The current implementation provides a foundation for a more complete event website.

### Event experience

- Add a configurable event countdown.
- Add event timezone selection.
- Add interactive event maps.
- Add a richer event schedule.
- Add event announcements.
- Add downloadable invitation cards.
- Add calendar integration.

### RSVP and ticketing

- Connect the RSVP form to a secure backend.
- Store registrations in a central database.
- Add email confirmation.
- Implement guest management.
- Generate real QR codes.
- Add server-side ticket verification.
- Support ticket cancellation and updates.
- Add RSVP confirmation emails.

### Guest experience

- Add dietary preference details.
- Support multiple guest profiles.
- Add personalized invitations.
- Add guest access dashboards.
- Add accommodation booking links.
- Add transport information and directions.

### Gallery and media

- Add more gallery categories.
- Support video galleries.
- Add optimized responsive images.
- Add lazy loading.
- Improve keyboard-accessible lightbox controls.

### Administration

- Build an event organizer dashboard.
- View and export guest registrations.
- Manage event details.
- Edit the event schedule.
- Manage gallery content.
- Track RSVP statistics.

### Technical improvements

- Add a production Tailwind CSS build.
- Improve accessibility and keyboard navigation.
- Add reduced-motion support.
- Pause background animation when the page is hidden.
- Add automated tests.
- Improve form security.
- Add structured metadata and SEO enhancements.
- Add robust error handling.
- Separate event configuration from presentation logic.

These are proposed enhancements, not features currently included in the repository.

---

## Troubleshooting

### Website styling is missing

Check that styles.css exists in the repository root and that every HTML page references it correctly:

~~~html
<link rel="stylesheet" href="styles.css">
~~~

Also verify that the Tailwind CSS CDN can load.

### Navigation links do not work

Check that all five HTML pages exist in the same directory and that their filenames match the navigation links exactly.

### Countdown does not show the expected date

Open script.js and check the target date in initCountdown(). The script switches to a manually configured 2026 date when the original 2025 date has passed.

### Starfield is not visible

Check that the page includes the starfield canvas or that the JavaScript successfully creates it. Open the browser developer console to check for Canvas API errors.

### Audio does not start

Audio playback requires user interaction in most modern browsers. Click the audio control and verify that the browser supports the Web Audio API.

### RSVP submission does not work

Check that the page contains the gala-rsvp-form element, the required guest name and email fields exist, their IDs match the JavaScript lookups, JavaScript is loading successfully, and LocalStorage is available.

### RSVP information is not available on another device

The current implementation stores data in the visitor's browser only. LocalStorage is not synchronized between browsers or devices.

### Gallery filters do not work

Check that each gallery filter button's data-filter value matches the corresponding gallery item's data-category value.

### Lightbox does not open

Check that gallery items contain an image element and that initGallery() runs after the page has loaded.

### Mobile navigation is not visible

Check that the mobile menu button exists, the .nav-links element is present, and the .mobile-open responsive CSS rule is applied.

---

## License

This project is licensed under the **MIT License**.

Copyright (c) 2026 CodewithTaimoor.

You are free to use, copy, modify, merge, publish, distribute, sublicense, and sell copies of the software, subject to the conditions of the MIT License.

See the [LICENSE](LICENSE) file for the complete license text.

---

## Author

**Muhammad Taimoor Mansha**

- GitHub: [@M-Taimoor-Mansha](https://github.com/M-Taimoor-Mansha)
- LinkedIn: [Muhammad Taimoor Mansha](https://linkedin.com/in/muhammad-taimoor-mansha-a09455228)
- Portfolio: [Personal Portfolio](https://m-taimoor-mansha.github.io/Portfolio/)

---

<p align="center">
  Crafted with HTML5, CSS3, Tailwind CSS, and Vanilla JavaScript.
  <br><br>
  <strong>THE CELESTIAL GALA 2025</strong>
  <br>
  An Enchanting Evening Under the Stars.
</p>
