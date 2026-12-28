---
title: 'Bob’s Computer Repair Shop'
description: 'A warm, tactile repair-shop experience with secure accounts, service selection, invoices, and reporting backed by Cosmos DB.'
category: 'Web app'
builtWithAI: true
tags: ['Angular', 'Node.js', 'Azure', 'Cosmos DB']
year: 2023
order: 2
status: 'Live'
demo: 'https://gsc-bcrs-student-be.azurewebsites.net/'
visual: 'code'
repository: 'https://github.com/GrimSyntaxCloud/BCRS'
image: 'images/projects/bcrs-home.webp'
imageAlt: 'Bob’s Computer Repair Shop homepage with warm stone surfaces, clay-orange accents, raised controls, and a three-dimensional CSS computer illustration.'
imageFit: 'contain'
screenshots:
  - src: 'images/projects/bcrs-services.webp'
    alt: 'The redesigned repair-service catalog with softly raised cards and clearly displayed service prices.'
    caption: 'A tactile service menu carries the new identity into the existing repair-selection flow, with the original prices and labor calculation preserved.'
    width: 960
    height: 1963
  - src: 'images/projects/bcrs-about.webp'
    alt: 'The About page with the original cartoon technician on a transparent background beside the shop story.'
    caption: 'The shop story keeps its original character illustration, now with a transparent background that blends into the warm interface.'
    width: 960
    height: 1381
---

## The project

Bob’s Computer Repair Shop is a web development project built around a computer repair business.

The deployed application credits Andres Macias, Patrick Wolff, and April Yang. This entry describes the team application rather than attributing every feature to one contributor.

## A more personal repair shop

For the 2026 redesign, I wanted the shop to feel modern, welcoming, and carefully made. Warm stone surfaces, clay-orange accents, and soft raised and inset shadows give the interface a neumorphic style. A computer illustration built with CSS anchors the homepage, while the existing About-page character now sits on a transparent background.

The same visual language carries through the service catalog, sign-in and registration, profile, cart, invoice screens, reporting, and administration views. Responsive layouts, visible keyboard focus, and scrollable tables keep the interface usable on smaller screens. The redesign preserves the existing service prices, account features, invoice calculations, and backend behavior.

## How the full-stack demo works

The **Register** flow uses fictional details and a unique demo password. Registered visitors can edit their profile, choose repair services and save invoices that persist across sessions. **My invoices** and **Purchases chart** show the account’s saved records.

**Sign in → Try guest demo** previews the app without registration. The guest account shares sample invoices and previews fictional administration screens. It cannot access registered accounts.

Registration, login, profile editing, password changes, account deletion, and invoice creation, viewing, and deletion use the backend and Cosmos DB. Passwords are hashed and sessions use secure HttpOnly cookies; the server checks ownership independently of the interface.

This portfolio demo places no real orders or payments. Use fictional profile details. Each account retains its latest 50 invoices, with capacity for 100 registered accounts. No original customer data was migrated. Email recovery is not configured, so keep your demo password.

## Demo data and cleanup

Registered accounts and visitor-added guest invoices are designed to expire after 96 hours. Editing an account does not extend its lifetime. Permanent fictional samples remain available.

The API is designed to reject expired records on access. The scheduled GitHub cleanup workflow is currently paused, so physical deletion is not guaranteed by a fixed deadline. Use fictional data only.

## The stack

Angular Material and PrimeNG provide interface components, and Chart.js displays service counts. The current demo serves the Angular frontend and Node.js API through Azure App Service Free (F1), under Azure for Students. The API uses Mongoose to access Cosmos DB's MongoDB-compatible interface.

The server calculates prices from the fixed catalog, validates adjustments, enforces account ownership, and bounds account and invoice storage. The restored demos use a shared Cosmos DB Free Tier account with app-specific collections and scoped database credentials.

## Explore the code

The frontend lives in `src`, and the deployed demo API lives in `api`. Original team coursework remains credited in the source and interface. The repository retains setup instructions and the earlier Static Web Apps deployment workflow; the current App Service edition was deployed separately.

The frontend runs Angular 21 LTS with compatible Material and PrimeNG libraries, and CI checks dependency advisories. The current deployment uses free service tiers under Azure for Students; the first request after inactivity may take longer.

## Built together, iterated together

The original application was a team coursework project. For the 2026 redesign, I worked with ChatGPT/Codex as a development collaborator: I chose the neumorphic direction, reviewed the working pages, and requested the final About-image cleanup. Together, we updated the presentation and checked the existing flows with automated tests and desktop and mobile browser checks.

“Built with AI” describes the development process. The application does not call an AI model or add an AI service cost. The original Static Web Apps deployment was replaced by the current App Service edition.
