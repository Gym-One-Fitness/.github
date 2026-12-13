# Gym One Fitness

**A workout app for members and a shared timetable for the people who run the gym.**

We’re building an iOS and Android app alongside a web workspace for Gym One Fitness. Members will be able to log a workout without a signal. When they book a class, the gym team will see the same booking on their register.

> **In development · v0.1 Foundation**
>
> We’re working on sign-in, shared records and a test environment. The first public release is estimated for **August–December 2027**.

[For members](#for-members) · [For gym teams](#for-gym-teams) · [Engineering](#engineering) · [Roadmap](#release-roadmap) · [URLs](#features-and-urls) · [Projects](#follow-the-work)

## For members

**Visiting Gym One today?** [Explore the gym](https://gymonefitness.co.uk/) · [Compare memberships](https://gymonefitness.co.uk/membership-types/) · [Meet the trainers](https://gymonefitness.co.uk/our-trainers/) · [Gym rules](https://gymonefitness.co.uk/gym-rules/) · [Get in touch](https://gymonefitness.co.uk/contact-us/)

### What you’ll be able to do in the app

- **Before a session**, choose exercises, save a routine or book a class. You’ll get reminders and can cancel from your phone.
- **At the gym**, show your QR membership card, start a rest timer and record sets, reps and weights offline.
- **After training**, review your visits, compare personal bests and see how your measurements have changed.

You’ll be able to create an account before joining. Entry and some classes will require an eligible membership. We’ll add App Store and Google Play links here when the app launches.

## For gym teams

A class booking shows how the two apps will work together. An administrator publishes a class with 12 places. A member books on their phone. The register now shows their name and the timetable shows 11 places left. If they cancel, that place becomes available again.

| Who | What’s planned |
| --- | --- |
| **Owners** | Start with a view of classes and bookings. Later releases add membership payments, attendance trends, revenue and retention reports. |
| **Administrators** | Invite staff and trainers, manage memberships and exercises, publish timetables and send announcements. |
| **Reception staff** | Check members in, verify eligibility, manage guest passes and fill cancelled places from waiting lists. |
| **Personal trainers** | Set availability and manage appointments, then assign programmes and review progress that clients choose to share. |

We’ll introduce these tools in stages. Staff will test the scanner and compare booking and payment records with the existing system before each handover.

**For other gym owners** · We’re building for one gym first. A future demo will use fictional members so you can explore the booking and reception workflows without seeing anyone’s personal records.

## Engineering

The mobile and web apps will share one C# API. We chose a modular monolith so a small team can deploy one service while keeping membership, booking and payment rules separate.

### How we’re testing bookings

A trainer should be able to run sessions at 10 am and 11 am back to back. An appointment that overlaps both should be refused. We tested two PostgreSQL rules in isolation. A partial unique index prevents duplicate active bookings. An exclusion constraint prevents two sessions from reserving the same room or trainer at overlapping times.

| Database test | Result |
| --- | --- |
| Book the same member into a class twice | Duplicate blocked |
| Cancel a booking and book again | Rebooking allowed |
| Reserve the same resource for overlapping times | Overlap blocked |
| Schedule adjacent sessions or reuse a released slot | Reservation allowed |

**Next test** · Two members request the last place at the same time. Only one should get a confirmation, and the other should keep their session credit.

## Technology

| Area | Planned tools | Design goal |
| --- | --- | --- |
| Mobile | React Native, Expo, TypeScript, encrypted SQLite | Save workouts offline and sync each entry once. |
| Web | Next.js, React, TypeScript | Make schedules and registers easy to use with a keyboard or touch screen. |
| API and data | ASP.NET Core, OpenAPI, EF Core, PostgreSQL | Apply the same booking rules across both apps. |
| Sign-in | OpenID Connect, Duende IdentityServer | Use one account and limit access by role and record. |
| Quality and delivery | Docker, GitHub Actions, Testcontainers, Playwright | Test database behaviour and browser journeys before release. |

We’ll check screen reader support, large text, keyboard navigation and contrast throughout development. Workout and progress records will be private by default.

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

We’ll pilot the first release with gym staff and selected members. The team will check whether members can finish a workout offline, book a class unaided and get help if check-in fails.

<details>
<summary>First release milestones and testing</summary>

| Stage | What we’ll demonstrate | Estimated completion |
| --- | --- | --- |
| v0.1 · Foundation | Sign in with a test account across clients and rehearse restoring the service. | Jan–Feb 2027 |
| v0.2–v0.3 · Accounts | Register, recover access, manage devices and update a profile across clients. | Mar–Apr 2027 |
| v0.4–v0.7 · Workouts | Build a plan, restart offline and sync a completed workout without duplicating progress. | May–Jul 2027 |
| v0.8–v0.9 · Gym access and booking | Test the card with the gym scanner. When two people request the last place, only one gets it. | Jul–Oct 2027 |
| Beta → v1.0 · Launch | Pilot with selected members, resolve accessibility and reliability issues and complete store review. | Aug–Dec 2027 |

</details>

<details>
<summary>Engineering effort and forecast assumptions</summary>

The forecast assumes one engineer working four focused days a week for 46 weeks a year, starting on 4 January 2027. It includes time for review, testing and fixes. We plan to use Codex with GPT‑6.3 Astra for implementation, tests and documentation.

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

## Features and URLs

The [current gym website](https://gymonefitness.co.uk/) is live. The following addresses show where each new service is planned.

| Destination | Planned address | First release |
| --- | --- | --- |
| Administration | `https://gymonefitness.co.uk/admin` | v1.0 |
| Reception and staff | `https://gymonefitness.co.uk/staff` | v2.0 |
| Personal trainers | `https://gymonefitness.co.uk/trainer` | v2.0 |
| Redesigned public website and online joining | `https://gymonefitness.co.uk/` | v3.0 |
| Customer account, bookings and payments | `https://gymonefitness.co.uk/account` | v4.0 |

The apps will use `https://auth.gymonefitness.co.uk` for sign-in and `https://api.gymonefitness.co.uk` for shared records.

## Follow the work

[Features and URLs](#features-and-urls) · [Delivery plan](#delivery-plan) · [Organisation projects](https://github.com/orgs/Gym-One-Fitness/projects)

Contributors with access can track mobile, web, API and documentation work on the [private v1.0 project board](https://github.com/orgs/Gym-One-Fitness/projects/1).
