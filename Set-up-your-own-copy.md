# Set up your own copy

This page is for a district's IT team. It says what you're getting into. The exact steps are kept with the code, so follow the [deployment guide](https://github.com/k12stack/k12-stack/blob/main/docs/deploy.md).

## What it's made of

- **A database:** Postgres, through Supabase. The numbered files in `supabase/migrations/` build it, and they run in number order.
- **A web app:** plain web files served from any web host.
- **Optional services:** AI drafting, phone notifications and connections to other systems. Each is off until you set it up.

## Two ways to run it

| | Cloud test copy | District server |
|---|---|---|
| **Good for** | Learning, demos and trials with made-up data | A district's own records, once you're ready |
| **Runs on** | Supabase and Vercel accounts you create | Your own hardware, with Supabase in Docker |
| **Data** | The made-up demo district only | Stays on the district's network |

## The path we suggest

1. Read the [project README](https://github.com/k12stack/k12-stack#readme) and the [security rules](https://github.com/k12stack/k12-stack/blob/main/docs/security.md).
2. Set up a cloud test copy and load the demo district. Never load the demo into a real district's database.
3. Walk through one stack with the office that would use it.
4. Look at the [import templates](https://github.com/k12stack/k12-stack/tree/main/templates). They show what data each stack needs, as spreadsheets.
5. Before anything real goes in, choose who besides administrators needs a second sign-in step, set up backups and practice restoring one. The backups you schedule inside K12 Stack start only after IT sets up the backup service and a second person approves your backup key. They don't include uploaded files yet, so copy those separately.

## The order to load a district

Each list builds on the ones before it, so this order saves rework.

1. **Places:** Schools and buildings, then the Org chart.
2. **People:** Job titles, Staff and accounts, Work calendars, Credential types, Positions, Clearances, Employees already on staff, Pay rates, then Employment contracts. Someone who works at two campuses gets a row for each.
3. **Students:** Students, Parents and guardians, School year and grading periods, Courses, Classes, then Class rosters. Teachers see their classes once these are in.
4. **Hiring and pay plans, if you use them:** Years of service, Pay plans, Job descriptions, Open jobs from the old system, then Applicants from the old system. These are on the website under **Human Resource, Import**, and not on the setup board. All but the applicants wait for a second person.
5. **Everything else:** Lunch account balances, Fees and fines, School events, Devices, and the transportation sheets.

The first three in that last group are new sheets for the family and student side.

## Stuck?

Ask in [Discussions](https://github.com/k12stack/k12-stack/discussions). Leave out server addresses, keys, passwords and real records. If you think you've found a security problem, follow the [security policy](https://github.com/k12stack/k12-stack/blob/main/SECURITY.md) and report it privately.
