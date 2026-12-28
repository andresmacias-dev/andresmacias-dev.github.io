---
title: 'Pets-R-Us'
description: 'A playful pet clubhouse with a warm illustrated design, secure accounts, and private appointment requests backed by Cosmos DB.'
category: 'Web app'
builtWithAI: true
tags: ['Express', 'EJS', 'Azure', 'Cosmos DB']
year: 2022
order: 6
status: 'Live'
demo: 'https://gsc-pets-r-us-student-be.azurewebsites.net/'
visual: 'web'
repository: 'https://github.com/GrimSyntaxCloud/pets-r-us'
image: 'images/projects/pets-r-us-home.webp'
imageAlt: 'The Pets-R-Us homepage with warm cream and terracotta colors, playful typography, and illustrated dog and cat companions.'
imageFit: 'contain'
screenshots:
  - src: 'images/projects/pets-r-us-grooming.webp'
    alt: 'The grooming page with a bubbly dog illustration, warm peach artwork, and the heading From scruffy to stunning.'
    caption: 'The clubhouse identity continues into the service pages, with original illustrations and a consistent route into appointment requests.'
    width: 1265
    height: 712
  - src: 'images/projects/pets-r-us-appointments.webp'
    alt: 'The sample appointment dashboard displaying Taylor Sample and a fictional grooming request.'
    caption: 'The public sample dashboard shows a permanent fictional record. Registered visitors have a separate, private view of their own requests.'
    width: 1265
    height: 712
---

## The project

Pets-R-Us began as my 2022 coursework project for a fictional pet-service business. In 2026, I brought it back online and redesigned it as a quirky, pet-loving clubhouse—while keeping the working full-stack experience at its center.

Visitors can explore grooming, boarding, and training, create an account, sign in, edit their profile, and save private appointment requests. The site demonstrates a real account-and-database flow without taking bookings or payments.

## A warmer kind of pet website

I wanted the design to feel like it belonged to people who love pets: a little goofy, welcoming, and full of personality. Cream, terracotta, peach, and honey colors pair with cocoa text, expressive Fraunces headings, and self-hosted DM Sans body text.

Original SVG pets appear throughout the site, from the homepage companions to the grooming bathtub and boarding bed. A small “Boop!” interaction adds playful feedback, and Ferdinand’s original dog-of-the-week spotlight became a photo feature. The same visual language carries through the service catalog, registration, sign-in, profile, and appointment screens.

The interface includes responsive navigation, visible keyboard focus, Escape-to-close navigation, and reduced-motion support. Text contrast and narrow-screen layouts were checked alongside the functional tests.

## How the full-stack demo works

**Take a peek inside** shows permanent, read-only sample appointments. The **Join the club** flow uses fictional details and a unique demo password, then lets visitors save a grooming, boarding, or training request. The clubhouse shows each visitor’s own requests, and **Edit profile** updates account details.

Requests do not reserve dates, send emails, or collect payments. Visitor accounts are designed to expire 96 hours after registration, with requests expiring no later than the account. The server is designed to reject expired access while preserving fictional samples. Scheduled GitHub cleanup is currently paused, and physical deletion is not guaranteed by a fixed deadline.

## Behind the clubhouse

Express renders EJS pages through the current Azure App Service Free (F1) deployment under Azure for Students. Passport handles authentication, passwords are hashed with scrypt, and form submissions use session-bound CSRF tokens. The server checks appointment ownership independently of the interface.

Cosmos DB’s MongoDB-compatible interface stores accounts, appointments, and sessions in app-specific collections. Pets-R-Us uses a shared Cosmos DB Free Tier account with credentials scoped to each app’s collections. The original Heroku and later Static Web Apps deployments have been replaced by this free Azure setup, which may take longer to start after inactivity.

The repository retains integration tests, dependency audits, and its earlier Static Web Apps packaging workflow; the current App Service edition was deployed separately. The redesign adds no paid assets, external font requests, or new backend services.

## Built together, iterated together

The original coursework was mine. For the hosting repairs and 2026 redesign, I worked with ChatGPT/Codex as a development collaborator. I set the direction, reviewed the working design, and asked for a warmer palette after the first version. Together, we implemented the illustrations, layouts, responsive behavior, and deployment updates, using browser checks and automated tests to verify the result.

“Built with AI” describes that development process. The app does not call an AI model or require an AI subscription.
