# Gym One Fitness

We’re building an iOS and Android app for Gym One Fitness members and a web workspace for the people who run the gym.

**In development · Foundation**

Our first goal is to let members log a workout without a signal, sync it once when they reconnect and book a class that appears immediately on the gym’s roster.

[Visit the gym](https://gymonefitness.co.uk/) · [Release roadmap](#release-roadmap) · [Delivery plan](#delivery-plan) · [Technology](#technology)

## What the first release will do

| For members | For gym administrators |
| --- | --- |
| Build a routine, start a rest timer and record sets and reps offline. | Maintain the exercise library and publish gym announcements. |
| Follow progress with measurements, goals and personal records. | Manage member accounts and onboard staff and personal trainers. |
| Show a digital membership card, review visits and book or cancel a class. | Publish class times, set capacity and see bookings and cancellations on one roster. |

Members will be able to register before joining the gym. Membership checks will apply to entry and eligible classes. Essential web administration will launch alongside the mobile app.

## Release roadmap

Each release builds on the previous one. The windows below are **engineering estimates as of 13 December 2026**. We’ll confirm launch dates after testing with gym staff and members.

| Release | What changes | Estimated delivery |
| --- | --- | --- |
| v0.1 · Foundation | Internal builds share sign-in, data and a test environment. | Jan–Feb 2027 |
| **v1.0 · Gym One Essentials** | **Members get the mobile app and administrators can operate it from the web.** | **Aug–Dec 2027** |
| v2.0 · Gym Operations | Reception manages visits and waiting lists. Trainers manage availability and appointments. | First half of 2028 |
| v3.0 · Memberships and Commerce | Online joining, plan changes, recurring payments, service packages and the new public website. | Mid-2028 to early 2029 |
| v4.0 · Coaching and Wellness | Trainer-led programmes, nutrition, private wellness records and customer self-service on the web. | Late 2028 to late 2029 |
| v5.0 · Community and Engagement | Challenges, achievements, optional leaderboards, rewards and the gym shop. | Early 2029 to mid-2030 |
| v6.0 · Business Intelligence and Commercial Readiness | Business reporting, operational automation and a separate demonstration environment with fictional data. | Mid-2029 to late 2030 |

## Delivery plan

We’ll test the first release on both mobile platforms and with administrators in the browser. Each stage has a practical check before we move on.

| Stage | What we’ll demonstrate | Estimated completion |
| --- | --- | --- |
| v0.1 · Foundation | Sign in with a test account across clients and rehearse restoring the service. | Jan–Feb 2027 |
| v0.2–v0.3 · Accounts | Register, recover access, manage devices and update a profile across clients. | Mar–Apr 2027 |
| v0.4–v0.7 · Workouts | Build a plan, restart offline and sync a completed workout without duplicating progress. | May–Jul 2027 |
| v0.8–v0.9 · Gym access and booking | Test the card with the gym scanner. When two people request the last place, only one gets it. | Jul–Oct 2027 |
| Beta → v1.0 · Launch | Pilot with selected members, resolve accessibility and reliability issues and complete store review. | Aug–Dec 2027 |

<details>
<summary>How we estimated engineering effort</summary>

We modelled one engineer using Codex with GPT‑6.3 Astra for implementation, tests and documentation. The forecast starts on 4 January 2027 and assumes four focused engineering days a week across 46 working weeks a year. It includes human review, integration, testing and fixes. The estimates reflect the work involved. We’ll measure the time saved with Codex as we go.

| Work | Additional engineering days |
| --- | ---: |
| Foundation | 12–20 |
| Accounts and profiles | 22–30 |
| Exercise library, workouts, offline sync and progress | 34–50 |
| Membership linking, entry, classes, administration and notifications | 30–44 |
| Pilot, fixes and release | 14–24 |
| **Total through v1.0** | **112–168** |
| v2.0 · Operations | 72–100 |
| v3.0 · Memberships and commerce | 85–130 |
| v4.0 · Coaching and wellness | 75–120 |
| v5.0 · Community and engagement | 65–100 |
| v6.0 · Reporting and commercial readiness | 45–80 |

The dates accumulate the shorter and longer estimates in release order. That’s why later windows overlap. We’ll revisit the estimates after Foundation and the member pilot. Scanner compatibility, migration checks, provider approvals and app store reviews can extend the calendar time.

</details>

## Technology

| Area | Planned stack | Why it matters |
| --- | --- | --- |
| Mobile | React Native, Expo, TypeScript and encrypted SQLite | Members can keep training when connectivity drops. |
| Web | Next.js, React and TypeScript | Administrators can work with schedules and rosters on larger screens. |
| Shared API | C#, ASP.NET Core and OpenAPI | Mobile and web apply the same membership and booking rules. |
| Data and identity | PostgreSQL, Entity Framework Core, OpenID Connect and Duende IdentityServer | One account works across devices with access scoped to each role. |
| Testing and delivery | Docker, GitHub Actions, Testcontainers and Playwright | We can test changes against real database behaviour and browser workflows before release. |

We’ll test screen readers, larger text, keyboard navigation and light and dark themes throughout delivery. Workout and progress records will be private by default.

## Follow the work

For current gym information, visit [Gym One Fitness](https://gymonefitness.co.uk/).

**Contributors with access** can open the [v1.0 delivery project](https://github.com/orgs/Gym-One-Fitness/projects/1) or browse [organisation projects](https://github.com/orgs/Gym-One-Fitness/projects). The delivery board is private.
