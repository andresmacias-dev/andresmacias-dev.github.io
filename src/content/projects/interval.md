---
title: 'Interval'
description: 'An expressive event-registration demo with server-side validation and clearly labeled sample statistics.'
category: 'Web app'
builtWithAI: true
tags: ['JavaScript', 'Node.js', 'Azure']
year: 2026
order: 21
status: 'Live'
demo: 'https://gsc-interval-student-be.azurewebsites.net/'
visual: 'web'
repository: 'https://github.com/GrimSyntaxCloud/javascript-showcase'
image: 'images/projects/interval-home.webp'
imageAlt: 'Interval event poster with acid-yellow typography, cobalt statistics, pink registration and optical ring artwork.'
imageFit: 'contain'
screenshots:
  - src: 'images/projects/interval-home.webp'
    alt: 'Interval event poster with acid-yellow typography, cobalt statistics, pink registration and optical ring artwork.'
    caption: 'The redesigned desktop experience.'
    width: 1600
    height: 739
  - src: 'images/projects/interval-mobile.webp'
    alt: 'Interval on a narrow mobile screen.'
    caption: 'A closer look at the responsive mobile experience.'
    width: 375
    height: 812
---

## The project

Interval recovers my JavaScript event-registration exercise as a fictional creative event. An oversized festival-poster layout uses acid yellow, cobalt and hot pink, optical ring artwork and a ticket-style registration form. Motion can be paused and respects reduced-motion preferences.

Use the fictional sample-fill option, submit the form and explore the three statistics views. The server validates the request and returns a clear result.

## A working API, with honest demo boundaries

The original backend returned a response without saving registrations. This version preserves that behavior: submissions are validated and discarded. There is no ticket, account, payment, email or real event booking. The charts use the original fixed sample arrays and do not change after a submission.

The restored demo serves the interface and Node.js API through Azure App Service Free (F1), under Azure for Students. The first request after inactivity may take longer. Server-side allowlists and request-size limits check submitted fields independently of the browser. No database is needed and no personal details need to be entered.

## Built together

I worked with ChatGPT/Codex to recover the coursework, develop its visual identity and repair the form workflow. We tested server validation, actual browser submission and the original chart values. The repository retains the earlier Static Web Apps checks; the current App Service package was deployed separately. The app adds no paid assets or services.
