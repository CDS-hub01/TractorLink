# TractorLink 🚜 — Agricultural Equipment Hiring Platform

TractorLink is a frontend agricultural technology platform concept designed to connect farmers with tractor operators for equipment-hiring services.

Built with HTML5, CSS3, and vanilla JavaScript, the project demonstrates an interactive experience for driver registration, tractor-service discovery, and driver management.

## Project Overview

The platform provides interfaces for visitors, tractor operators, and administrators. Operators can submit their information for review, while visitors can browse approved driver profiles. A demonstration admin dashboard provides controls for reviewing and managing submitted driver registrations.

## Features

### Homepage
- Agricultural platform introduction.
- Explanation of how the platform works.
- Featured tractor operators.
- Platform benefits and testimonials.
- Responsive navigation.

### Driver Registration
- Driver registration form.
- Personal and contact information collection.
- Location and service information.
- Experience and daily rate details.
- Form validation and registration feedback.

### Hire a Driver
- Display approved tractor operators.
- Filter drivers by state.
- Filter by tractor service.
- Driver profile information and daily rates.

### Admin Dashboard
- View registered drivers.
- Separate pending and approved registrations.
- Approve submitted driver registrations.
- Remove registered drivers.
- View registration statistics.

### Interface Features
- Light and dark themes.
- Theme preference persistence.
- Mobile hamburger navigation.
- Responsive layouts.
- Preloaded sample driver profiles.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and forms |
| CSS3 | Responsive styling and layouts |
| JavaScript ES6+ | Application logic and interactions |
| localStorage | Browser-based driver data and theme persistence |
| Font Awesome | Interface icons |
| Google Fonts | Typography |

## Project Structure

```text
TractorLink/
├── index.Html       # Main landing page
├── Register.html    # Driver registration page
├── Hire.html        # Driver discovery and filtering
├── Admin.html       # Demonstration admin dashboard
├── style.css        # Main stylesheet
├── script.js        # Application functionality
└── README.md        # Project documentation
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/CDS-hub01/TractorLink.git
```

### 2. Open the project

Open the cloned folder in Visual Studio Code or another code editor.

### 3. Run locally

Use the Visual Studio Code Live Server extension or another local development server to launch the main HTML page.

**Note:** The repository currently uses mixed-case HTML filenames. Use the exact filename casing when opening pages and when referencing them in links. Case-sensitive hosting environments require every link to match the actual filename exactly.

## How the Application Works

1. Visitors explore the TractorLink homepage.
2. Tractor operators submit their details through the registration form.
3. JavaScript validates the submitted information.
4. Valid registrations are stored in browser localStorage with a pending status.
5. The admin dashboard displays submitted registrations.
6. The demonstration admin interface can approve or remove driver records.
7. Approved drivers are displayed on the hiring page.
8. Visitors can filter available drivers by state and tractor service.

## Current Limitations

TractorLink is a frontend-only portfolio project and is not a production-ready hiring platform.

- **No backend or database:** Driver records are stored in browser localStorage.
- **No secure user authentication:** The registration flow does not establish protected user accounts.
- **No protected administrator access:** The admin dashboard is a frontend demonstration and does not provide server-side authentication or authorization.
- **No complete booking workflow:** Driver discovery is implemented, but bookings are not processed through a server-backed system.
- **No payment integration:** Payments and transactions are not processed.
- **Browser-specific data:** Registrations and approvals are limited to the browser where they were created.
- **No real-time location tracking:** Location information is registration data; GPS tracking is not implemented.

Do not use this demonstration to store sensitive personal information or manage real customer bookings.

## Future Improvements

- Backend integration and database storage.
- Secure user authentication and role-based access control.
- Separate farmer and driver dashboards.
- Server-backed tractor-hiring and booking workflows.
- Payment gateway integration.
- GPS and location-based driver discovery.
- Booking notifications and status updates.
- Automated tests and stronger form validation.

## Learning Objectives

This project demonstrates practical frontend development concepts, including:

- Multi-page website development.
- Responsive web design.
- JavaScript DOM manipulation.
- Form validation and event handling.
- Array methods such as `filter()` and `map()`.
- Browser storage with `localStorage`.
- Dynamic content rendering.
- Managing application state without a frontend framework.

## Author

**Christian Dearson Sokari**

Frontend Developer | HTML, CSS & JavaScript

- GitHub: [@CDS-hub01](https://github.com/CDS-hub01)
- LinkedIn: [Christian Sokari](https://www.linkedin.com/in/christian-sokari-53a682281)

---

Built as part of my frontend development journey. Feedback and contributions are welcome!
