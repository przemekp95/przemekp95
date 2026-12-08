# Przemysław Pietrzak

Full-stack TypeScript engineer in Warsaw, Poland. I build and operate web
applications with React, Next.js, and Node.js. My work includes API design,
third-party integrations, and production releases.

<a href="https://pietrzakprzemyslaw.pl/"><img src="./assets/contact-portfolio.svg" width="14" height="14" alt=""> Portfolio</a> · <a href="https://www.linkedin.com/in/przempietrzak/"><img src="./assets/contact-linkedin.svg" width="14" height="14" alt=""> LinkedIn</a> · <a href="mailto:contact@pietrzakprzemyslaw.pl"><img src="./assets/contact-email.svg" width="14" height="14" alt=""> Email</a>

[Po polsku ↓](#po-polsku)

- **[CASN](#casn--modernizing-a-live-publishing-system)** — CMS migration & production releases
- **[PP Solutions](#pp-solutions--b2b-platform)** — Backend integrations & production operations

## CASN · Modernizing a live publishing system

I helped move CASN from Laravel and Blade to Next.js. The
[deployment run](https://github.com/przemekp95/casnnext/actions/runs/33251388912)
passed, and the public health endpoint reported the Git revision from that run.

- I integrated Directus with the existing MySQL content tables. Editors work
  in Directus, and Next.js reads published content directly from MySQL.
  I kept existing media URLs working through a read-only mount for legacy uploads.
- I updated the release workflow to use immutable application and Nginx images.
  It verifies the expected Git revision and restores the previous application
  release if the candidate fails its health check.

[Live site](https://casn.pl/) ·
[Next.js source](https://github.com/przemekp95/casnnext) ·
[Directus integration PR](https://github.com/przemekp95/casnnext/pull/317) ·
[Laravel predecessor](https://github.com/przemekp95/casn2)

## PP Solutions · B2B platform

I developed and maintain a bilingual platform that connects public enquiries
with project and billing workflows. PostgreSQL integration tests covered
booking changes, cancellations, and repeat webhook delivery. Browser smoke
tests passed in production at three screen widths.

- I built Fastify modules for enquiries, projects, and billing, and kept
  the OpenAPI contract in sync with the generated TypeScript client used
  by Next.js. I separated payment history reads from webhook processing
  and paginated provider events in the admin panel.
- I connected Cal.com to the CRM through signed webhooks. An enquiry
  reference links the booking to the right record through rescheduling,
  cancellation, and repeat delivery.
- I moved Polish and English site copy into Payload so editors can update it
  without an application release. I added a pre-release check that blocks
  the switch to a new version while CMS database migrations are pending.

[Live IT site](https://it.ppsolutions.com.pl/en)

## Also on GitHub

- [Personal portfolio](https://github.com/przemekp95/wizytowka) · A Next.js
  and NestJS app with asynchronous contact delivery, retries, and signed webhooks.
- [Milan salary calculator](https://github.com/przemekp95/italy) · An explainable
  calculation with integer-cent arithmetic and a public demo.

**Main stack** · TypeScript, React, Next.js, Node.js (NestJS, Fastify),
PostgreSQL, MySQL, Docker, and GitHub Actions. I also work with PHP/Symfony.

## Po polsku

Buduję i utrzymuję aplikacje full-stack w TypeScript. W CASN zintegrowałem
Directusa z istniejącą bazą MySQL i dodałem weryfikację wersji po wdrożeniu.
W PP Solutions rozwijam backend Fastify i połączyłem rezerwacje Cal.com z CRM
przez podpisane webhooki.
