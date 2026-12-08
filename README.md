# Przemysław Pietrzak

> Full-stack TypeScript engineer based in Warsaw, Poland.
> I build and operate applications with React, Next.js, and Node.js/NestJS.
> My work spans API design, asynchronous processing, third-party integrations,
> and production releases. I also build and modernize PHP/Symfony systems.

<!-- markdownlint-disable MD033 -->
<p align="center">
  <img
    src="assets/readme-banner.svg"
    alt="Przemysław Pietrzak — Full-stack TypeScript Developer"
  />
</p>

<p align="center">
  <a href="https://pietrzakprzemyslaw.pl">
    <img
      src="https://img.shields.io/badge/Portfolio-pietrzakprzemyslaw.pl-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white"
      alt="Portfolio"
    />
  </a>
  &nbsp;&nbsp;
  <a href="https://www.linkedin.com/in/przempietrzak/">
    <img
      src="https://img.shields.io/badge/LinkedIn-Przemyslaw_Pietrzak-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white"
      alt="LinkedIn"
    />
  </a>
  &nbsp;&nbsp;
  <a href="mailto:contact@pietrzakprzemyslaw.pl">
    <img
      src="https://img.shields.io/badge/Email-contact%40pietrzakprzemyslaw.pl-1f2937?style=for-the-badge&logo=gmail&logoColor=white"
      alt="Email"
    />
  </a>
</p>
<!-- markdownlint-enable MD033 -->

## Case study · Modernizing a live publishing system

I helped move [CASN](https://casn.pl/) from Laravel and Blade templates to a Next.js
publishing platform. My work covered the CMS integration and production
release process, including a later move from Strapi to Directus.

- **Editorial workflow.** I integrated Directus with the existing MySQL content
  tables and kept Next.js reading published content directly from MySQL. This
  lets editors manage content through Directus while the public site serves
  articles independently of the CMS API. I kept existing media URLs working
  through a read-only mount for legacy uploads.
- **Release safety.** I updated the deployment workflow to use immutable
  application and Nginx images and verify the expected Git revision through
  the public health endpoint. I added a rollback path that restores the prior
  application release if the candidate fails its health check.
- **Result.** The Directus smoke test and production deployment passed. The
  live health endpoint reported the same revision as the successful deployment.

[Live site](https://casn.pl/) ·
[Next.js source](https://github.com/przemekp95/casnnext) ·
[Laravel predecessor](https://github.com/przemekp95/casn2) ·
[CMS pull request](https://github.com/przemekp95/casnnext/pull/317) ·
[Deployment run](https://github.com/przemekp95/casnnext/actions/runs/33251388912)

## Case study · PP Solutions B2B platform

I developed and maintain a bilingual platform that connects public enquiries
with internal project and billing workflows.

- **Backend.** I built Fastify modules for enquiries, projects, and billing
  and kept the OpenAPI contract in sync with the generated TypeScript client
  used by Next.js. For billing, I separated payment history reads from
  webhook processing and paginated provider events in the admin panel.
- **Integrations.** I connected Cal.com to the CRM through signed webhooks.
  An enquiry reference ties the booking to the right record, and the integration
  handles rescheduling, cancellations, and repeat delivery. I also moved Polish
  and English site copy into Payload so it can be edited without an application
  release, while preserving public URLs.
- **Production operations.** I added a pre-release check that blocks the
  switch to the new version if CMS database migrations are pending. I maintain
  browser smoke tests for the public site, including page rendering and consent
  behavior.

The public site is live in Polish and English. Production browser checks passed
at three screen widths. PostgreSQL integration tests covered the booking
lifecycle and repeated webhook delivery.

[Live IT site](https://it.ppsolutions.com.pl/en) ·
[Project overview](https://pietrzakprzemyslaw.pl/en)

## Other selected projects

### [ORGON — HR system](https://product-web-production-4e4f.up.railway.app/product)

HR system developed in one monorepo with a Symfony API and worker,
a Next.js web application, Go tooling, and PostgreSQL.

- Architecture: separate command, query, and event buses; infrastructure
  ports and adapters; transactional outbox with idempotent handlers,
  retries, and dead-letter states.
- Delivery: four Railway services, automated CI gates, daily PostgreSQL
  backups, and isolated restore drills.
- Stack: `PHP 8.2+`, `Symfony 7.4`, `Doctrine`, `Messenger`, `Next.js 16`,
  `TypeScript`, `Go`, `PostgreSQL`, `Docker`, `Railway`.

### [Personal portfolio](https://pietrzakprzemyslaw.pl/)

Bilingual full-stack portfolio with a Next.js frontend, NestJS backend,
and an asynchronously delivered contact form.

- Architecture: ports and adapters plus repository pattern in the contact
  and portfolio modules; outbox delivery with retry/backoff, idempotency,
  and signed provider webhooks.
- Code: [przemekp95/wizytowka](https://github.com/przemekp95/wizytowka).
- Stack: `TypeScript`, `React`, `Next.js 16`, `NestJS 11`, `MongoDB`,
  `Prisma`, `REST`, `GraphQL`, `Docker`, `Playwright`.

## Skills

- Frontend and mobile: `TypeScript`, `React`, `Next.js`, `React Native`, `Expo`,
  `Flutter`, `HTML5`, `CSS3`, `Tailwind CSS`.
- Backend and APIs: `Node.js`, `NestJS`, `Fastify`, `PHP`, `Symfony`,
  `Laravel`, `REST`, `GraphQL`, `OpenAPI`, `Webhooks`, `WebSockets/Socket.IO`,
  `Messenger`.
- Data and messaging: `PostgreSQL`, `MySQL`, `MongoDB`, `Redis`, queues,
  and background jobs.
- Architecture and patterns: microservices architecture, distributed services,
  modular monolith, Clean/Hexagonal Architecture, ports and adapters,
  DDD-style bounded contexts, CQRS, Event Sourcing, aggregates and domain
  events, projections, outbox/inbox, state machines, idempotency,
  and retry/backoff.
- Delivery: `Docker`, `GitHub Actions`, `Jenkins`, `Railway`, `Render`, `Nginx`.
- Testing: `Playwright`, `Jest`, `React Testing Library`, `PHPUnit`, `PHPStan`,
  and executable BDD scenarios.

## Current Focus

I am focused on full-stack TypeScript, React, and Node.js roles.
I also bring hands-on PHP/Symfony experience for APIs, queues,
integrations, legacy modernization, and distributed web and mobile systems.

## Contact

- Portfolio: [pietrzakprzemyslaw.pl](https://pietrzakprzemyslaw.pl)
- LinkedIn: [linkedin.com/in/przempietrzak](https://www.linkedin.com/in/przempietrzak/)
- Email: [contact@pietrzakprzemyslaw.pl](mailto:contact@pietrzakprzemyslaw.pl)
- Location: Warsaw, Poland

## Po polsku

W CASN pracowałem nad modernizacją serwisu z Laravel/Blade do Next.js.
Zintegrowałem Directusa z istniejącą bazą treści MySQL, zachowałem obsługę
starszych adresów plików i wdrożyłem kontrolę wersji aplikacji po publikacji.
Procedura wdrożenia przywraca poprzednią wersję aplikacji, jeśli kontrola
gotowości nowej wersji się nie powiedzie.

W PP Solutions rozwijam backend Fastify i kontrakt OpenAPI dla paneli Next.js.
Połączyłem rezerwacje Cal.com z CRM, przeniosłem treści w obu językach do
Payload i dodałem kontrolę migracji CMS przed wdrożeniem na produkcję.

Tworzę i wdrażam aplikacje full-stack w TypeScript: React i Next.js
po stronie frontendu oraz Node.js i NestJS po stronie backendu.
Rozwijam też systemy PHP/Symfony, API, kolejki, integracje i procesy w tle.
