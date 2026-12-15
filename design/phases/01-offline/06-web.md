# Web design

The React app for viewing and editing events. It is offline-first: once loaded, it works with no network.

> **This is the design as planned before the build.** For how the product works today, see [How the repos fit together](../../../architecture.md) and each repo's README.

## At a glance

- A React, Vite and TypeScript app served by nginx: the day view is the main page, with week and month views and a pop-up form for adding, editing, moving and deleting events, including holidays.
- Events live in persistent browser storage, with export and import to a file as the backup.
- After the first visit the app opens offline, and a notice offers Reload when a new version is ready.
- Vitest covers the date logic and components; Playwright end-to-end tests run from a test image in the pipelines.

## Contents

- [Design](#design)
  - [Front end](#front-end)
  - [Testing](#testing)
  - [Trade-offs](#trade-offs)
- [Deferred](#deferred)

See also: [Design overview](../../overview.md)

## Design

- **Front end:** React, Vite and TypeScript, with date-fns for date calculations, TanStack Query for loading and refreshing events, React Router for the screens' addresses, and Tailwind CSS for styling.
- **Serving:** nginx serves the app from the cluster. After it loads, it works with no network.
- **Data layer:** reads and writes events in browser storage. There is no server-side API.
- **Persistent storage:** on first use, the app asks the browser to make its storage persistent, so the browser doesn't clear it to free space.
- **Export/import:** all events can be exported to a file and imported back. Both are done by hand, whenever wanted.
- **Import replaces:** an import replaces all events in the browser with the file's, after a confirmation.
- **Export is the backup.** It is also how the data will move to a server later (see [Design overview: Future plan](../../overview.md#future-plan)).
- **Schema upgrades:** a compatible schema change only adds optional fields, so older events need no upgrade. A breaking change upgrades the existing browser data on load, and the same upgrade runs on imported files. After a rollback, an older app can still open newer data from the same major version; see [Event data: Schema changes](../../schemas/event.md#schema-changes).
- **Export files** record their schema version. See [Versioning](../../workflows/02-versioning.md).
- **Storage limits:** browser storage belongs to one browser and one app address, and clearing the site's data wipes it. [GitOps design](03-gitops.md) keeps the address stable.
- **Opens offline:** after the first visit, a service worker (a browser feature that keeps the app's own files) lets the app open with the stored events even while the cluster is down. A new version downloads in the background, and a notice offers Reload; nothing changes until it is chosen.
- **Events** follow the shared schema in [Event data](../../schemas/event.md).
- **Seed data:** sample events can be loaded into browser storage during development, and reset at any time. Loading and resetting seed data is for development only, and is never available in the real app. `calendar-notes-web` owns the seed data.

### Front end

The main screen pieces are:

- **Toolbar:** the page's header, above every view. It has Today, back and forward arrows, a label for what's shown (the month, the week's range or the single day) as the page's main heading, and tabs for Month, Week and Day, with the current one highlighted. Each is a link to the new address, so it can open in a new tab. The tabs keep the shown date.
- **NoticeBanner:** a full-width banner at the top of the page, above the toolbar, for app notices such as import's bad-file error. Any screen piece can raise a notice, and screen readers announce it as an alert. It stays until it is closed with its × button or replaced by the next notice, and only one shows at a time.
- **MonthView:** a 6-week grid, with weeks starting on Monday. Each cell shows as many event titles as fit its height, then "+N more". A holiday looks different from the other events.
  - Clicking the day number or "+N more" opens that day in the day view. Clicking empty space in a cell adds an event on that day.
- **WeekView:** 7 columns (Monday to Sunday), each a stack of event cards, with today's column marked. It loads the whole week in one read. On a narrow screen the 7 columns stay and the page scrolls sideways. Clicking empty space in a column adds an event on that day.
- **DayView:** the main page. The app opens on it, showing today. It has one wide column of event cards, headed by the short date like the week view's columns, as the toolbar's label already gives the full date. Clicking empty space in the column adds an event on that day.
- **Addresses:** each view has its own address with the shown date in it: `/day/<date>`, `/week/<date>` and `/month/<date>`. `/` goes to today's day view. The back button and bookmarks keep the date. The toolbar's Today button, arrows and tabs change the address.
- **Event order:** in every view, a day's holidays come before its other events.
- **EventCard:** the title and a color strip; a holiday looks different, as in the month view. Click it to edit.
- **EventForm:** a pop-up for adding and editing, with a choice to mark the event as a holiday, and Delete when editing. Editing can also change the event's date, which moves it to another day.
- **Today** is the browser's local date.
- **Dates and time zones:** all date calculations work on calendar days, not on moments in time, so a clock change or a different time zone never moves an event to another day. See [Event data](../../schemas/event.md).

### Testing

- **Front-end unit and component tests (Vitest):** fast checks of the date logic, the components and schema upgrades, with no server. The upgrade checks use saved data in an older schema, and newer data with fields an older app doesn't know. The date logic checks cover clock-change days, the ends of months and years, and more than one time zone.
- **End-to-end tests (Playwright):** a real browser against the throwaway web app, at desktop size, covering the main flows: add, edit, move to another date and delete; navigation; export and import. Each test is a user scenario. It walks one high-level flow the way a user would, finding things by their role and label, and ends by checking the outcome the user cares about, such as an event showing on its day. It doesn't check the screen's details, which the unit and component tests cover. The tests ship as a test image next to the app image. See [CI/CD workflow](../../workflows/01-ci-cd.md).
- **Script tests:** tests for the repo's pipeline script. See [CI/CD workflow](../../workflows/01-ci-cd.md).
- **Where tests run:** only in the pipelines, never before a commit. See [CI/CD workflow](../../workflows/01-ci-cd.md).

### Trade-offs

| Trade-off                                                                                                                                                                                                    | Costs                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------- |
| **Browser storage vs a server:** Simple and fast, and it works with no network.                                                                                                                              | Events live in one browser only, so export is the backup. Export is manual, so someone has to remember to do it. |
| **Import replaces vs merges:** Simple and predictable.                                                                                                                                                       | Anything not in the file is lost, so export first, by hand, if unsure.                                           |
| **Calendar days vs moments in time:** An event belongs to a day, so it can never slip to the day before or after.                                                                                            | An event can't have a start time, and adding one later means a schema change.                                    |
| **End-to-end tests as user scenarios vs checking each screen:** Each test stays tied to what a user does and gets, so a restyle or a reworded heading doesn't break it, and the slow browser tests stay few. | A wrong detail on screen, such as a badly formatted date, is caught only if a unit or component test checks it.  |
| **Upgrading browser data on load:** Existing events keep working after an upgrade, with no step by hand, and imported files get the same upgrade. | Only compatible schema changes are safe to roll back across (see [Event data: Schema changes](../../schemas/event.md#schema-changes)); a breaking one is one-way. |
| **Seeded data vs empty storage:** Sample events make the views easy to see and test.                                                                                                                                                                                                                                                                                                                                                                                                                                               | The seed set has to be kept in step with the event schema.                                                                                                                                                                                                                                                                                               |

## Deferred

1. **Storage errors.** A clear message with a retry button when the browser can't read or write its storage. Dropped as a rare case: today a failed open stops the app, with the error in the browser's console. Revisit: if it happens in practice.
