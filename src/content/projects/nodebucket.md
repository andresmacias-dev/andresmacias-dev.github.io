---
title: 'Nodebucket'
description: 'A calm Angular task workspace with drag-and-drop, accessible move controls and persistent Cosmos DB storage.'
category: 'Web app'
builtWithAI: true
tags: ['Angular', 'Node.js', 'Azure', 'Cosmos DB']
year: 2023
order: 3
status: 'Live'
demo: 'https://gsc-nodebucket-student-be.azurewebsites.net/'
visual: 'web'
repository: 'https://github.com/GrimSyntaxCloud/nodebucket'
image: 'images/projects/nodebucket-home.webp'
imageAlt: 'Nodebucket workspace with lilac accents, a completion ring, and Todo and Done task cards.'
imageFit: 'contain'
screenshots:
  - src: 'images/projects/nodebucket-home.webp'
    alt: 'Nodebucket workspace with lilac accents, a completion ring, and Todo and Done task cards.'
    caption: 'The redesigned board, shown with controlled fictional tasks, keeps task entry and movement in one workspace.'
    width: 1265
    height: 1054
  - src: 'images/projects/nodebucket-signin.webp'
    alt: 'Nodebucket sign-in page with the prefilled shared-demo employee ID and Open demo button.'
    caption: 'The sign-in explains the shared workspace and its sample-data rules before visitors enter.'
    width: 1265
    height: 771
---

## The project

Nodebucket is a task management project with a straightforward workflow: add a task, organize it, and move it to done. Originally built as WEB 450 coursework, the project was later deployed on Azure.

## How the shared demo works

The shared demo uses employee ID **1007**. Visitors can add sample tasks and move them between **Todo** and **Done** by dragging or using a move button. Tasks persist across reloads.

Everyone shares this board and can change visitor-created tasks. A permanent fictional sample task is protected from deletion. It holds up to 50 tasks and is intended for sample data, so please do not enter personal information. The employee number opens the demo; it is not private account authentication.

## Demo data and cleanup

The board is shared and visitor-created tasks are intended for temporary fictional use. The shared employee board and permanent sample task remain available.

The scheduled GitHub cleanup workflow is currently paused, so do not rely on a fixed physical deletion deadline. The restored demo uses a shared Cosmos DB Free Tier account, with a collection and credentials scoped to the app.

## The interface

Angular Material provides the form fields, cards, and controls. Angular CDK handles dragging tasks between the lists. Tasks can be added through a validated form and removed using a confirmation dialog. Move buttons provide a keyboard and touch alternative to dragging, using the same saved task operations.

I worked with AI to redesign the app as a graphite, warm-grey and lilac workspace. A completion ring reflects the actual board, task cards show their status, and mobile layouts keep entry and movement controls usable. The redesign preserves the database-backed task flow.

## Behind the interface

The current Azure App Service Free (F1) deployment serves the frontend and Node.js API under Azure for Students. The API stores tasks in Cosmos DB through its MongoDB interface. The same task operations run through Express for local development.

The backend validates task input, limits stored tasks, and detects conflicting updates. The repository retains integration tests and its earlier Static Web Apps build workflow; the current App Service edition was deployed separately.

The current demo uses Azure free service tiers; the first request after inactivity may take longer. The frontend runs Angular 21 LTS with compatible Material and PrimeNG libraries. CI checks dependency advisories alongside the automated tests and production build.
