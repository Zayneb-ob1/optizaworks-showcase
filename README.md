# OptizaWorks — Digital Agency Platform

> A presentation-only showcase of the OptizaWorks website. The production source code, backend, infrastructure configuration, credentials, and database remain private and are not included in this repository.

![OptizaWorks home experience](screenshots/home-hero.png)

## Project overview

OptizaWorks is a bilingual digital-agency platform designed to present software engineering services, institutional work, proprietary products, industry references, and company news through a polished, accessible experience.

The project combines a premium public website with a secure content-management dashboard. Its visual language balances strong technology positioning with the clarity and credibility required by public institutions, professional organizations, and growing businesses.

## Main features

- Responsive bilingual website in English and French
- Services presentation with an interactive circular navigator
- Filterable portfolio with project case studies and pagination
- Institutional references organized by sector
- Product-suite presentation for connected business modules
- News publishing and filtering experience
- Accessible FAQ and conversion-focused contact journey
- Secure administration dashboard for content and contact messages
- CMS-style message inbox with read, archive, search, notes, and status workflows
- SEO-ready metadata, structured data, sitemap, robots directives, and social previews

## Tech stack

| Area | Technology |
| --- | --- |
| Framework | Next.js 15, App Router |
| Language | TypeScript |
| Interface | React 19, Tailwind CSS |
| Motion | Framer Motion, Lenis |
| Data layer | Drizzle ORM, SQLite |
| Validation | Zod |
| Quality | ESLint, TypeScript, Lighthouse |

## Technical highlights

- Server-first App Router architecture with focused client boundaries
- Typed content contracts shared between public pages and administration tools
- Responsive image delivery through Next.js image optimization
- Route-level metadata, canonical URLs, Open Graph data, structured data, sitemap, and robots configuration
- Secure server-side authentication and authorization for administration routes
- Parameterized data access and validated server actions
- Bilingual rendering integrated across navigation, content, metadata, and user interactions
- Mobile-conscious rendering that defers off-screen section work without changing the visual experience
- Reduced-motion support and keyboard-accessible interactive controls

## Challenges and solutions

### Premium visuals without a heavy experience

The Hero and service presentation needed to feel distinctive while remaining practical on mobile devices. The solution uses optimized local imagery, CSS compositing, restrained motion, and deferred off-screen rendering instead of large videos or heavy 3D assets.

### One experience for two languages

English and French content affect navigation labels, page metadata, layouts, and dynamic content. A shared locale strategy keeps server-rendered pages and client interactions synchronized while preserving crawlability.

### Institutional portfolio at scale

Projects and partner organizations require different categories, media treatments, official links, and pagination. Structured content models keep these entries consistent and make future CMS migration straightforward.

### Public contact flow and administrative follow-up

The public form and private dashboard have different security and usability needs. Validated submissions, protected administration routes, message statuses, archival workflows, and internal notes provide a clear separation between public input and internal operations.

### Performance across content-rich pages

The website contains imagery, motion, reusable layouts, and dynamic content. Responsive images, lazy loading, server rendering, route splitting, reduced-motion behavior, and off-screen rendering controls reduce initial browser work while preserving the design.

## Screenshots

### Home and services

![OptizaWorks Hero and services](screenshots/home-hero.png)

### Portfolio

![OptizaWorks portfolio](screenshots/portfolio.png)

### Institutional references

![OptizaWorks institutional references](screenshots/references.png)

## Live demo

[Visit OptizaWorks](https://optizaworks.com)

Deployment availability may vary while the public release is being finalized.

## Credits

- Product strategy, design, and engineering: **OptizaWorks**
- Project presentation: **Zayneb-ob1**
- Institutional names, trademarks, and website previews remain the property of their respective organizations and are shown only as public project references.

## Repository scope

This showcase intentionally contains only:

- `README.md`
- Public website screenshots in `screenshots/`

It does **not** contain application source code, backend code, environment files, API credentials, database files, private configuration, internal documentation, client records, build output, or dependencies.
