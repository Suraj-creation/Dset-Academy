<p align="center">
  <img src="docs/readme/project-art.webp" alt="Miniature storefront opening into a digital training workshop" width="220">
</p>

<h1 align="center">DSeT Academy &amp; Consulting</h1>

<p align="center"><strong>Connect small businesses with digital consulting, training, and practical resources in one site.</strong></p>

DSeT Consulting’s web platform combines service pages, academy programs, lead intake, and an editorial system. Its Next.js and TypeScript application includes a public catalog and separate admin workflows supported by a database schema and migrations.

## Public site

Visit the [DSeT site](https://dset-academy.vercel.app). Start in the [academy](src/pages/academy/index.tsx) and [product catalog](src/pages/product/index.tsx) to see how programs and services are presented. The [project overview](documentation/01-project-overview.md) explains how visitors become inquiries.

## Content operations

The [blog workflow](documentation/08-blog-approval-workflow.md) documents drafting, role-based review, scheduled publishing, and author profiles. The [database guide](documentation/07-database-guide.md) describes how the persisted content is organized.

## Run locally

```sh
npm ci
npm run dev
```

Open `http://localhost:3000`. Use the [getting-started guide](documentation/02-getting-started.md) for local environment settings. Email, lead integrations, and AI scoring depend on configured services.

## Author

**Repository maintainer** [Suraj Kumar](https://github.com/Suraj-creation). Developed for DSeT Consulting with the [project contributors](https://github.com/Suraj-creation/Dset-Academy/graphs/contributors).
