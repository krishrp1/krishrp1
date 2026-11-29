<!-- Header: Capsule Render, charcoal fading into deep cobalt, white type, a single fade-in. -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0d0d0d,55:141826,100:1e2a52&height=180&section=header&text=Krish%20Ramesh%20Pareet&fontColor=f2f2f2&fontSize=44&fontAlignY=42&desc=Full-Stack%20Developer%20%C2%B7%20Backend%20Engineering%20%C2%B7%20AI%2FML&descAlignY=66&descSize=16&animation=fadeIn" width="100%" alt="Krish Ramesh Pareet. Full-Stack Developer, Backend Engineering, AI/ML." />
</p>

<p align="center">
  I build web products end to end: typed Next.js frontends, FastAPI and Node backends,<br />
  and PostgreSQL schemas that stay correct when payments and records are involved.
</p>

<p align="center">
  <a href="https://krish-pareet.vercel.app/"><b>Portfolio</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://www.linkedin.com/in/krish-pareet-3b949031b/"><b>LinkedIn</b></a>
  &nbsp;&middot;&nbsp;
  <a href="mailto:krishrpareet@gmail.com"><b>Email</b></a>
</p>

<br />

## About

I study Computer Science and Business Systems at B.M.S. College of Engineering, Bengaluru (B.E., expected 2028). The degree pairs core CS with how organisations actually run, and that shapes what I like to build: software where money, orders or records depend on the data model.

Right now I am a Software Developer on the college's ERP Portal. Outside it, I learn by building full projects and shipping them.

<table>
  <tr>
    <td width="33%" valign="top"><b>Start from the data</b><br /><sub>Schemas, constraints and transactions first. The interface is easier when the data cannot go wrong.</sub></td>
    <td width="33%" valign="top"><b>Own the whole slice</b><br /><sub>From the database model to the server action to the button, so the boundaries line up.</sub></td>
    <td width="33%" valign="top"><b>Build for real people</b><br /><sub>Keyboard and screen-reader support, reduced motion, and fallbacks when a service is down.</sub></td>
  </tr>
</table>

## Now

**Software Developer · B.M.S. College of Engineering (ERP Portal)** &nbsp;<sub>Oct 2026 – present</sub>

Finance and Fee Management module of a college-wide ERP (8 schemas, 138 tables).

- Refining a PostgreSQL 16 schema: `NUMERIC(12,2)` money, append-only receipt triggers, computed fee-clearance views.
- FastAPI services and Next.js / TypeScript portals for fee demands, challans and role-based access.
- Razorpay with HMAC-verified webhooks and idempotent settlement; refunds kept safe under concurrency with row-level locking. Verified by 66 smoke checks and 9/9 concurrency tests.

## Stack

| | |
|---|---|
| **Languages** | Python · C++ · JavaScript · TypeScript · SQL |
| **Frontend** | React.js · Next.js · HTML5 · CSS3 · Tailwind CSS |
| **Backend** | FastAPI · Node.js · REST APIs · Prisma ORM · JWT authentication · Razorpay API |
| **Databases** | PostgreSQL · Supabase · MySQL · Oracle |
| **Tools** | Git · GitHub · VS Code · Postman · Vercel · Test-driven development · GenAI and prompt writing |
| **Core CS** | Data structures and algorithms · DBMS · Operating systems · Computer networks · OOP · System design · Concurrency · Database normalisation |

## Featured projects

### ExoScope AI
An exoplanet-vetting observatory: a dual-view 1D CNN classifies NASA Kepler light curves as confirmed planet or false positive.

<sub>Next.js 16 · TypeScript · FastAPI · TensorFlow/Keras · Plotly.js</sub>

- 4,136 labelled Kepler signals, split by host star so no test star is seen in training.
- 96.0% ROC-AUC and 90.4% accuracy on 626 held-out signals, with 44.6K parameters.
- A FastAPI backend with WebSocket training telemetry behind an interactive Next.js observatory.

[Live demo](https://exoscope-ai.vercel.app/) &nbsp;·&nbsp; [Repository](https://github.com/krishrp1/exoscope-ai)

### A&amp;I Laundry Basket
A laundry and dry-cleaning service with a live site and the backend to run it: quotes, orders, an admin dashboard and transactional email.

<sub>Next.js · TypeScript · Prisma · PostgreSQL (Supabase) · Tailwind CSS</sub>

- Quote-to-order conversion and a nine-stage fulfilment pipeline, from pending to delivered.
- Custom JWT and bcrypt admin authentication with no third-party auth provider.
- Every status change recorded in an order history and emailed to the customer; the database sits behind deny-all row-level security.

[Live site](https://ai-laundry-basket.vercel.app/) &nbsp;·&nbsp; [Repository](https://github.com/krishrp1/ai-laundry-basket)

### Kreku AI Command Centre
An interface in the shape of a personal AI operating system, in charcoal liquid glass, with a 3D core, a draggable dashboard and a streaming assistant.

<sub>Next.js · React · TypeScript · Tailwind CSS · React Three Fiber · Gemini API</sub>

- A React Three Fiber glass core at the centre of thirteen draggable widgets, each marked live or simulated, with the layout saved.
- A streaming Gemini assistant with an offline fallback and per-visitor rate limiting on Upstash Redis, a command palette and a simulated terminal.
- State in Zustand and TanStack Query; heavy 3D code loaded only when it is needed.

[Live site](https://kreku-ai-command-centre.vercel.app/) &nbsp;·&nbsp; [Repository](https://github.com/krishrp1/kreku-ai-command-centre)

### Cram Cloud
A study platform for semester-scoped notes, comments and discussion forums.

<sub>Next.js · PostgreSQL · Prisma · JWT authentication · Supabase Storage</sub>

- Role-based access from one permission table, re-checked against the database on every request, with moderation and an audit log.
- PDFs upload straight to a private Supabase Storage bucket through signed URLs, up to 50 MB, and are verified before they are recorded.
- JWT sessions in HttpOnly cookies, Postgres behind deny-all row-level security, and 48 Vitest tests.

[Live demo](https://cram-cloud.vercel.app/) &nbsp;·&nbsp; [Repository](https://github.com/krishrp1/cram-cloud)

## GitHub

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=krishrp1&show_icons=true&hide_rank=true&custom_title=GitHub%20activity&hide=stars,issues,contribs&hide_border=true&bg_color=0d0d0d&title_color=f2f2f2&text_color=a3a3a3&icon_color=7f9cf5&cache_seconds=21600" alt="GitHub statistics for krishrp1" />
  <img height="165" src="https://streak-stats.demolab.com?user=krishrp1&hide_border=true&background=0d0d0d&ring=7f9cf5&fire=7f9cf5&currStreakNum=f2f2f2&sideNums=f2f2f2&currStreakLabel=f2f2f2&sideLabels=a3a3a3&dates=737373&stroke=262626" alt="GitHub contribution streak for krishrp1" />
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/krishrp1/krishrp1/output/contributions.svg" width="100%" alt="Contribution graph for krishrp1, in grey with the busiest days in cobalt" />
</p>

## Contact

<p>
  <a href="https://krish-pareet.vercel.app/">krish-pareet.vercel.app</a> &nbsp;·&nbsp;
  <a href="https://github.com/krishrp1">github.com/krishrp1</a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/krish-pareet-3b949031b/">in/krish-pareet</a> &nbsp;·&nbsp;
  <a href="mailto:krishrpareet@gmail.com">krishrpareet@gmail.com</a>
</p>

<!-- Footer: the three working principles, set quietly. -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:1e2a52,45:141826,100:0d0d0d&height=72&section=footer&text=Start%20from%20the%20data.%20Own%20the%20whole%20slice.%20Build%20for%20real%20people.&fontSize=15&fontColor=f2f2f2&animation=fadeIn" width="100%" alt="Start from the data. Own the whole slice. Build for real people." />
</p>
