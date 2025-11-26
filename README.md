# WanderAI Frontend

WanderAI is a travel-planning frontend that showcases a multi‑page user flow for planning trips with an AI assistant. It is built as a static website using HTML, CSS, and Bootstrap, and demonstrates the complete journey from landing on the homepage to generating and viewing detailed itineraries and trip history.

> Repository: `evotyindia/wanderai_frontend_project`  
> Stack: HTML, CSS, Bootstrap, Google Fonts, static assets

---

## Live Flow Overview

The app is organized as a set of linked pages:

1. **[`index.html`](index.html)** – Homepage / Marketing Landing  
2. **[`login.html`](login.html)** – Existing user login  
3. **[`signup.html`](signup.html)** – New user registration  
4. **[`planner.html`](planner.html)** – Trip preference form (itinerary planner)  
5. **[`itinerary.html`](itinerary.html)** – Generated itinerary display  
6. **[`history.html`](history.html)** – Past and upcoming trip history  
7. **[`css/styles.css`](css/styles.css)** – Global styles for all pages  
8. **`assets/`** – Images and static media (e.g., hero background, destination images)

The navigation bar on each page links the experience together so that a user can move between Home, Features, Destinations, Login, Sign Up, Planner, Itinerary, and History.

---

## Pages

### 1. `index.html` – Homepage

The main landing page for WanderAI.

**Key sections:**

- **Navbar**
  - Fixed‑top Bootstrap navbar.
  - Branding/Logo: *WanderAI*.
  - Navigation links: `Home`, `Features`, `Destinations`, `Login`, `Sign Up`.
- **Hero Section**
  - Large hero area with headline, subheadline, and primary CTA button (e.g., *“Plan Your Dream Trip”*).
  - Background image is controlled via CSS (`.hero-section` using `hero-bg.jpg`).
- **Destinations Carousel**
  - A Bootstrap carousel section (`#destinations`) showing popular destinations with images and caption overlays.
  - Highlights sample locations to showcase visual appeal.
- **Features Section**
  - Card-based layout for core features, e.g.:
    - AI‑powered itinerary generation
    - Personalized recommendations
    - Budget and time optimization
  - Each feature is represented with an icon, title, and short description.
- **Footer**
  - Standard footer with copyright.
  - Space for links to `Terms`, `Privacy`, or social media if needed.

This page serves as the marketing entry point for the WanderAI experience and funnels users into login/sign‑up or directly into planning.

---

### 2. `login.html` – Login Page

User authentication view for returning users.

**Structure:**

- **Navbar**
  - Consistent with the rest of the site (branding, navigation).
- **Auth Container**
  - Centered card (`.auth-container`, `.auth-card`) with:
    - Title: “Welcome Back”
    - Login form (`<form action="planner.html">`) that navigates to the planner on submission.
    - Inputs (conceptual):
      - Email / Username
      - Password
      - Remember me (optional)
    - Submit button (e.g., *“Login”*).
  - Links for “Forgot password?” and “Create an account” can be added inside the card.

> Note: In this static version, the form `action` simply redirects to `planner.html` without backend validation.

---

### 3. `signup.html` – Sign Up Page

Registration page for new WanderAI users.

**Structure:**

- **Navbar**
  - Same structure as other pages for a cohesive UX.
- **Auth Container**
  - Card-based layout similar to `login.html`.
  - Title: “Create Account”.
  - Registration form (`<form action="planner.html">`) that routes to the planner after submission.
  - Typical inputs (conceptual):
    - Full name
    - Email
    - Password
    - Confirm password
    - Optional fields such as preferred travel style or home country.
  - Primary CTA button (e.g., *“Sign Up”*).

As with login, authentication is not implemented; the project focuses on the UI/UX flow.

---

### 4. `planner.html` – Itinerary Planner

Main form page where users define their trip preferences before generating an itinerary.

**Layout:**

- **Navbar** – mirrors the global navigation.
- **Planner Card**
  - Within a `.container`, a `.card-custom` titled “Create Your Dream Itinerary”.
  - Form (`<form action="itinerary.html">`) with fields like:
    - Destination (city/country)
    - Start date & end date or duration in days
    - Budget range
    - Number of travelers
    - Preferences (e.g., nature, nightlife, culture, food)
    - Travel pace (relaxed / balanced / packed)
  - Submission button (e.g., *“Generate Itinerary”*).

Submitting the form navigates the user to `itinerary.html`, simulating itinerary generation.

---

### 5. `itinerary.html` – Itinerary Display

Read-only view where the generated trip plan is displayed day by day.

**Key elements:**

- **Navbar** – consistent navigation.
- **Itinerary Hero**
  - `header.itinerary-hero` to show destination title and basic info (destination name, dates, tagline).
- **Timeline**
  - A `.container` wrapping a `.timeline` with multiple `.timeline-item` blocks.
  - Each timeline item represents a day (e.g., *Day 1*, *Day 2*) and lists activities, locations, times, and notes.
  - Visual cues (icons, colored markers) likely styled in `styles.css`.

This page exemplifies how an AI-generated itinerary could be structured and presented to the user.

---

### 6. `history.html` – Trip History

Shows the user’s past and upcoming trips.

**Layout:**

- **Navbar**
  - Same top navigation layout as other views.
- **History List**
  - `<h2>Trip History</h2>` title.
  - A Bootstrap grid within `.container` → `.row` → multiple `.col-md-4` columns.
  - Each column contains a `.card-custom` representing a single trip:
    - Destination name
    - Trip dates
    - Short description or highlights
    - “View details” / “Replan” / “Duplicate” CTA buttons (conceptual).
  
This page is useful for showcasing how a user might manage and revisit itineraries generated by WanderAI.

---

## Styling – `css/styles.css`

The `styles.css` file defines consistent styling used across all HTML pages.

**Core design tokens:**

```css
:root {
    --primary-color: #008080;
    --secondary-color: #20B2AA;
    --accent-color: #FF7F50;
    --text-dark: #333333;
    --text-light: #f8f9fa;
}
```

- **Typography**
  - Global font family: `'Outfit', sans-serif`.
  - Text color defaults to `var(--text-dark)`.
- **Layout & Components**
  - `.hero-section`
    - Full‑viewport hero: `height: 100vh`.
    - Background image: `url('../assets/hero-bg.jpg') no-repeat center center/cover`.
    - Overlays / positioning for content.
  - `.navbar`, `.card-custom`, `.auth-container`, `.auth-card`
    - Customized around Bootstrap classes for a modern, teal-themed UI.
  - Utility classes for spacing, buttons, and timelines.

**Assets:**

- The CSS references images from the `assets/` folder, such as:
  - `assets/hero-bg.jpg` for the home hero.
  - Additional potential destination images for carousels and trip cards.

---

## Getting Started

Because this is a purely frontend, static project, setup is minimal.

### Prerequisites

- Any modern web browser (Chrome, Firefox, Edge, Safari).
- Optionally:
  - A local HTTP server (for cleaner relative paths and to mimic production hosting).

### Run Locally

1. **Clone the repository**

   ```bash
   git clone https://github.com/evotyindia/wanderai_frontend_project.git
   cd wanderai_frontend_project
   ```

2. **Open the site**

   - Option A: Double‑click `index.html` in your file explorer to open it in a browser, or:
   - Option B: Start a simple HTTP server:

     ```bash
     # Python 3
     python -m http.server 8000

     # then open
     # http://localhost:8000/index.html
     ```

3. **Navigate the flow**

   - Start at `index.html` (Home).
   - Use the navbar to go to `Login` or `Sign Up`.
   - After login/sign‑up, you are redirected to the planner.
   - Generate an itinerary (simulated) and view it on `itinerary.html`.
   - Explore `history.html` to see trip history.

---

## Project Goals & Limitations

This repository is focused on the **UI/UX** of a travel planning app; it does **not** implement:

- Actual authentication or session management.
- Real AI integration or API calls to generate itineraries.
- Persistence of trips (no backend database).

Instead, it is ideal as:

- A design prototype for WanderAI.
- A starting point for integrating real APIs and backend logic.
- A static demo for marketing or portfolio purposes.

---

## Possible Enhancements

If you want to extend this project:

- **Add a backend** (Node/Express, Django, Laravel, etc.) for:
  - User registration & login.
  - Storing itineraries and trip history in a database.
- **Integrate AI/LLM APIs** (e.g., OpenAI, travel APIs):
  - Dynamically generate day‑by‑day itineraries on form submission.
- **Improve UX**
  - Form validation, loading states, error messages.
  - Editable itineraries and shareable links.
- **Deploy**
  - Host on GitHub Pages, Vercel, or Netlify for easy public access.

---

## License

Add your chosen license here (e.g., MIT, Apache 2.0, or proprietary). If no license is provided, all rights are reserved by default.
