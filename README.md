# Awesome Headless CMS [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of headless CMS platforms, tools, starters, and resources for decoupled content architecture.

A headless CMS manages and delivers content via API — no front-end assumptions. Your content, your stack.

**[Contributing](CONTRIBUTING.md)**

---

## Contents

- [Self-Hosted](#self-hosted)
- [Git-Based](#git-based)
- [SaaS (Reference)](#saas-reference)
- [Frontend Starters](#frontend-starters)
- [API Tools](#api-tools)
- [Visual Page Builders](#visual-page-builders)
- [Articles & Guides](#articles--guides)

---

## Self-Hosted

Deploy on your own server. No vendor lock-in, full data ownership.

- [UnfoldCMS](https://github.com/hpakdaman/unfoldcms) - Laravel + React + shadcn/ui CMS with REST API v1 (42 endpoints), HMAC-signed webhooks, and headless mode for Next.js, Astro, SvelteKit, and Nuxt. [unfoldcms.com](https://unfoldcms.com)
- [Cockpit](https://github.com/agentejo/cockpit) - Lightweight PHP headless CMS with REST API and flat-file storage option. ★1.8k
- [Craft CMS](https://github.com/craftcms/cms) - PHP CMS with flexible content modeling and GraphQL API. ★3.6k
- [Directus](https://github.com/directus/directus) - Wraps any SQL database with auto-generated REST and GraphQL APIs. ★36k
- [Ghost](https://github.com/TryGhost/Ghost) - Node.js publishing platform with memberships, newsletters, and REST API. ★54k
- [KeystoneJS](https://github.com/keystonejs/keystone) - TypeScript-first GraphQL CMS and app framework for Node.js. ★9.9k
- [October CMS](https://github.com/octobercms/october) - Laravel-based CMS with REST API and plugin marketplace. ★11k
- [Payload CMS](https://github.com/payloadcms/payload) - TypeScript headless CMS built into Next.js. REST and GraphQL APIs. ★43k
- [Strapi](https://github.com/strapi/strapi) - Leading open-source headless CMS. Auto-generates REST and GraphQL from your schema. ★72k
- [Wagtail](https://github.com/wagtail/wagtail) - Django CMS with REST and GraphQL headless mode. Used by NASA, Google, Mozilla. ★20k
- [Webiny](https://github.com/webiny/webiny-js) - Serverless CMS on AWS Lambda + DynamoDB + S3. GraphQL API, multi-tenancy. ★7k

## Git-Based

Content lives in your Git repo. Version history, PR-based editorial workflows, zero database.

- [UnfoldCMS](https://github.com/hpakdaman/unfoldcms) - Database-backed with full REST API; also exports static content. Webhooks trigger front-end rebuilds on publish. [unfoldcms.com](https://unfoldcms.com)
- [Decap CMS](https://github.com/decaporg/decap-cms) - Git-based CMS for static site generators. Runs in the browser, GitHub/GitLab backend. ★19k
- [Statamic](https://github.com/statamic/cms) - Laravel CMS with flat-file and database modes. Git-sync for content. ★5k
- [TinaCMS](https://github.com/tinacms/tinacms) - Markdown/MDX/JSON with Git version control, visual editing, and GraphQL queries. ★13k

## SaaS (Reference)

Cloud-hosted headless CMS platforms — no self-hosting, managed infrastructure.

- [Contentful](https://www.contentful.com) - Enterprise headless CMS with REST and GraphQL APIs, global CDN.
- [DatoCMS](https://www.datocms.com) - GraphQL-first headless CMS with image optimization and real-time previews.
- [Hygraph](https://hygraph.com) - GraphQL-native CMS with content federation for complex digital ecosystems.
- [Prismic](https://prismic.io) - Headless page builder with visual editor, optimized for Next.js and Nuxt.
- [Sanity](https://www.sanity.io) - API-based CMS with GROQ query language and customizable Studio editor.
- [Storyblok](https://www.storyblok.com) - Hybrid headless CMS with real-time visual editor and component-based structure.

## Frontend Starters

Pre-configured starters connecting popular front-end frameworks to headless CMS backends.

### Next.js
- [nextjs-corporate-starter](https://github.com/strapi/nextjs-corporate-starter) - Strapi + Next.js starter for corporate websites. ★1k
- [Payload Components](https://www.payload-components.xyz/) - MIT registry and CLI for installing wired Payload CMS blocks into Payload v3 and Next.js projects.
- [UnfoldCMS + Next.js integration guide](https://unfoldcms.com/unfoldcms-nextjs-integration) - REST API walkthrough for consuming UnfoldCMS headlessly in Next.js.

### Astro
- [astro-strapi-starter](https://github.com/VirtusLab-Open-Source/astro-strapi-starter) - Astro + Strapi with block-based content and Tailwind CSS v4. ★500+
- [StudioCMS](https://github.com/withstudiocms/studiocms) - SSR headless CMS built for the Astro community. ★800+
- [UnfoldCMS + Astro integration guide](https://unfoldcms.com/unfoldcms-astro-integration) - REST API walkthrough for consuming UnfoldCMS headlessly in Astro.

### SvelteKit
- [UnfoldCMS + SvelteKit integration guide](https://unfoldcms.com/unfoldcms-sveltekit-integration) - REST API walkthrough for consuming UnfoldCMS headlessly in SvelteKit.

### Nuxt
- [UnfoldCMS + Nuxt integration guide](https://unfoldcms.com/unfoldcms-nuxt-integration) - REST API walkthrough for consuming UnfoldCMS headlessly in Nuxt.

## API Tools

Libraries and clients for querying headless CMS APIs.

- [Apollo Client](https://github.com/apollographql/apollo-client) - GraphQL client with caching and state management. Works with any GraphQL headless CMS. ★19k
- [graphql-request](https://github.com/jasonkuhrt/graphql-request) - Minimal GraphQL client for simple headless CMS queries. ★5.6k
- [TanStack Query](https://github.com/TanStack/query) - Async state management for fetching and caching CMS API responses. ★43k

## Visual Page Builders

Open-source drag-and-drop builders that sit on top of any headless CMS.

- [Puck](https://github.com/measuredco/puck) - React visual editor. Connects to any data source or headless CMS API. ★3k

## Articles & Guides

In-depth articles on headless CMS architecture, selection, and implementation.

- [The Complete Guide to Headless CMS in 2026](https://unfoldcms.com/blog/complete-guide-headless-cms-2026) - Everything you need to know about headless CMS architecture, trade-offs, and selection.
- [What Is a Headless CMS?](https://unfoldcms.com/blog/what-is-headless-cms) - Plain-English explanation of headless CMS, how it differs from traditional CMS, and when to use it.
- [Headless CMS vs Traditional CMS: Key Differences (2026)](https://unfoldcms.com/blog/headless-cms-vs-traditional-cms-key-differences) - Side-by-side comparison of headless and coupled CMS architectures.
- [7 Benefits of Headless CMS for Modern Websites](https://unfoldcms.com/blog/benefits-of-headless-cms) - Performance, flexibility, security, and developer experience benefits explained.
- [How to Choose a Headless CMS: 10-Point Checklist (2026)](https://unfoldcms.com/blog/how-to-choose-a-headless-cms-checklist) - A decision framework for evaluating and selecting a headless CMS.
- [Headless CMS and SEO: What Actually Matters in 2026](https://unfoldcms.com/blog/headless-cms-and-seo) - How headless CMS affects SEO and what to watch out for.
- [Headless CMS Security: Why Decoupled Is Safer (2026)](https://unfoldcms.com/blog/headless-cms-security-why-decoupled-is-safer) - Security benefits of the headless architecture and how to harden your setup.
- [API-First CMS: REST vs GraphQL for Content Delivery](https://unfoldcms.com/blog/api-first-cms-rest-vs-graphql) - When to choose REST vs GraphQL for your headless CMS API.
- [Headless CMS Architecture: How the Frontend-Backend Split Works](https://unfoldcms.com/blog/headless-cms-architecture-explained) - Technical deep dive into decoupled CMS architecture patterns.
- [When NOT to Use a Headless CMS: 5 Signs (2026)](https://unfoldcms.com/blog/when-not-to-use-a-headless-cms) - Honest guide on when a traditional or hybrid CMS is the better choice.
- [Headless CMS for JAMstack: When It Actually Helps](https://unfoldcms.com/blog/headless-cms-for-jamstack-when-it-helps) - How headless CMS fits into a JAMstack architecture and when it adds value.
- [CMS Webhooks: Trigger Front-End Rebuilds on Publish](https://unfoldcms.com/blog/cms-webhooks-trigger-frontend-rebuilds/) - How to wire up CMS webhooks to trigger Next.js/Astro/SvelteKit rebuilds automatically.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC0](LICENSE)
