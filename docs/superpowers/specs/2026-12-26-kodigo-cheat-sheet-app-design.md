# Kodigo: offline cheat sheet app (design)

Status: awaiting approval. "Kodigo" is the repository name, used here as the working app name.

Items marked **(proposed)** were not asked for; they are suggestions to accept or change.

## Intent

Students and working people need quick answers, even offline. The app holds cheat sheets, shortcuts and practical tips, presented as short learning modules, plus the user's own notes.

## Goals

- Browse and search cheat sheets covering general topics, coding, Git, software engineering, fixing things, cars and electrical wiring.
- Create personal cheat sheet notes.
- Read each sheet as an easily digestible learning module.
- Single sign-on with Google.
- Work offline.
- **(proposed)** Success test: with no signal, a user gets from opening the app to the answer in about 10 seconds.

## Non-goals for the first version (proposed)

Sharing or publishing notes to other users, comments or ratings, AI features, payments, ads, a web or desktop version, languages other than English, video game cheat codes.

"Cheat codes and hacks" is read here as shortcuts, commands and practical tips.

## Anti-goals (proposed)

- A sign-in wall that stops someone reading a sheet.
- Losing a user's note.
- Wiring or car advice that is unchecked or does not say which country it applies to.
- Long articles where a short card would do.
- Content on defeating locks, immobilisers, meters or other people's security.

## Constraints

- Flutter, Android and iPhone (decided).
- Google sign-in (asked for). On iPhone, Apple's review guideline 4.8 also requires an equivalent privacy-focused login, so **Sign in with Apple** is offered there.
- Both stores require in-app account deletion for apps that create accounts.
- Publishing: Google Play developer account (USD 25, once) and Apple Developer Program (USD 99 a year). iPhone builds need macOS or a cloud build service.
- Sheet text and diagrams are written for this app or used under a licence that allows it, with credit. Nothing is copied from other cheat sheets.

## Approaches considered

| Approach | Trade-off |
|---|---|
| **A. Flutter app, local storage, Firebase for sign-in and backup** | One codebase for both phones, reliable offline. Store fees, and iPhone needs a Mac or cloud build. |
| B. Installable web app | No stores or fees. Offline storage less dependable, especially on iPhone. |
| C. Android only, Kotlin | Smallest native build. Leaves out iPhone users. |

**Chosen: A** (the user's choice), for dependable offline use on both kinds of phone.

## Screens (proposed)

1. **Home:** search box at the top, then categories, favourites and recently opened.
2. **Category:** list of its sheets.
3. **Sheet:** the learning module.
4. **My notes:** list, create, edit, delete.
5. **Account and settings:** sign in or out, backup status, delete account, light or dark theme.

## Learning module format (proposed)

Each sheet has, in order:

1. **Quick answer:** a one-screen card of the most used commands, values or steps.
2. **Learn it:** short sections, one idea each, with examples or diagrams.
3. **Watch out:** warnings and common mistakes.
4. **Check yourself:** 3 to 5 multiple-choice questions with the answer explained.

A sheet can be marked as favourite or learned. That state is kept on the phone.

## Search

Works offline, shows results as the user types, and covers both built-in sheets (title, tags, body) and the user's notes. Title and tag matches rank above body matches. Results show whether each is a sheet or a note. A search with no results offers to create a note with that title.

## Notes

Title, category, tags and body. The body supports headings, lists and code blocks (Markdown). Code blocks can be copied with one tap. Notes work without signing in.

## Sign-in and backup (proposed)

- Signing in is optional and only adds backup and sync of notes across the user's devices. The first sign-in needs a connection.
- The phone's copy of a note is what the app reads and edits. Changes are sent to Firebase when a connection returns.
- Existing notes are added to the account at first sign-in, after the user confirms.
- If the same note was edited on two devices, the newer edit wins and the older one is kept as a separate copy.
- Deletions sync to the other devices.
- On sign-out the user chooses to keep the notes on this phone or remove them. Notes belonging to one account are never uploaded to another without confirmation.
- Deleting the account removes the account and its cloud notes, and asks the same keep-or-remove question for the phone.
- Each user can read and write only their own notes, enforced by Firebase security rules.

## Content

Sheets are bundled with the app, so they work from first launch. New and corrected sheets arrive with app updates. **(proposed)**

Starter set **(proposed)**:

| Category | Sheets |
|---|---|
| General | Keyboard shortcuts, unit conversions, basic first aid, emergency numbers, lost or slow phone |
| Git | Everyday commands, branching and merging, undoing mistakes and reflog, stash, resolving conflicts, bisect |
| Software engineering | Big-O, HTTP status codes, SQL joins, SOLID, design patterns, system design trade-offs, security checklist, debugging method |
| Coding | Python, JavaScript, HTML and CSS, regex, Linux commands, Docker |
| Fixing things | Unclogging drains, router problems, shutting off water, gas and power, screw and drill bit sizes |
| Cars | Jump-starting, changing a tyre, dashboard warning lights, fuses, OBD-II codes, fluid checks |
| Electrical | Wire colours, breaker reset, wire gauge and current, switch and outlet diagrams, grounding, multimeter use |

**Region (proposed):** the Philippines (230 V, 60 Hz, Philippine Electrical Code), because "kodigo" is the Filipino word for a cheat sheet.

**Safety rule:** every first aid, fixing, car and electrical sheet shows its region, its sources and the date it was checked. It ships in a release only after a person qualified in that field has checked it. Electrical sheets say which work needs a licensed electrician.

## Acceptance checks

- Fresh install in airplane mode: every sheet opens, search works, a note can be created and is still there after restarting.
- Sign-in with Google, create a note offline, reconnect: the note appears on a second device.
- Edit one note on two offline devices: both versions survive.
- Delete account: its cloud notes are gone.

## Left to the builder

Package choices (for example, the local database and search index), visual style, sheet file format, project structure and automated tests.

## Needed from the owner before release

A Firebase project, the two developer accounts, and reviewers for the safety-sensitive sheets.
