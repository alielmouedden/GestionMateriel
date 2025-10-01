# IT Asset Management System - Blueprint

## Overview

This document outlines the plan for creating the frontend of an IT Asset Management System. The application will be a single-page application (SPA) built with modern web technologies. It will feature role-based access control, data visualization, and a responsive design.

## Project Structure

```
frontend-only/
├── index.html (Login)
├── dashboard.html
├── utilisateurs.html
├── materiels.html
├── fournisseurs.html
├── affectations.html
├── demandes.html
├── interventions.html
├── profile.html
├── assets/
│   ├── css/
│   │   ├── tailwind.css
│   │   └── custom.css
│   ├── js/
│   │   ├── theme.js
│   │   ├── auth.js
│   │   ├── dashboard.js
│   │   ├── forms.js
│   │   ├── charts.js
│   │   └── mock-data.js
│   └── images/
└── components/
    ├── header.html
    ├── sidebar.html
    ├── footer.html
    └── modals/
```

## Design Specifications

### Color Palette

- **Primary:** Green (emerald) - Main: `#10B981`, Dark: `#059669`, Light: `#34D399`
- **Background:** White: `#FFFFFF`, Light Gray: `#F9FAFB`, Dark Gray: `#374151`
- **Text:** Dark: `#1F2937`, Light: `#6B7280`
- **Status Colors:** Success: `#10B981`, Warning: `#F59E0B`, Error: `#EF4444`, Info: `#3B82F6`

### Theme
- Light mode (default) and Dark mode with a toggle.

## Tech Stack

- **HTML5:** Semantic markup
- **CSS:** Tailwind CSS
- **JavaScript:** Vanilla JavaScript for interactivity
- **Charts:** Chart.js for data visualization
- **Icons:** Lucide Icons

## Implementation Plan

### Phase 1: Login + Dashboard + Basic Layout Components
- Create the project structure.
- Implement the Login page (`index.html`).
- Implement the main layout including `header.html`, `sidebar.html`, and `footer.html`.
- Create the initial Dashboard page (`dashboard.html`).

### Phase 2: User Management + Material Management Pages
- Implement the User Management page (`utilisateurs.html`) with a table of users.
- Implement the Material Management page (`materiels.html`) with an inventory table.

### Phase 3: Request System + Assignment System Pages
- Implement the Requests page (`demandes.html`) for material and intervention requests.
- Implement the Assignments page (`affectations.html`) to track asset assignments.

### Phase 4: Intervention Management + Supplier Management
- Implement the Interventions page (`interventions.html`) for technicians.
- Implement the Suppliers page (`fournisseurs.html`).

### Phase 5: Theme System + Interactive Components
- Implement the theme switching functionality in `theme.js`.
- Build interactive components like modals, toasts, and loaders.

### Phase 6: Polish + Animations + Responsive Testing
- Add animations and micro-interactions.
- Perform thorough responsive testing and polish the UI.

## Current Task: Phase 1 - Initial Setup

- [x] Create the `blueprint.md` file.
- [ ] Create the project directory structure.
- [ ] Create empty files for all pages, components, and assets.
- [ ] Start with the implementation of the Login Page (`index.html`).
