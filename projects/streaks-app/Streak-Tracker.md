# Streak-Tracker

Project plan and notes, saved October 20, 2026

## Project idea

A simple app that tracks "streaks" for any subject the user chooses. It runs offline and uses only the device's built-in date and time for calendar logic. Built as a first web development project, using HTML and CSS now and JavaScript as it is learned in class. Background: basic Python and C++.

## Stack

- **HTML/CSS:** Build the whole interface first.
- **JavaScript:** Adds behavior later. Coming from Python and C++, loops, conditionals, and functions will feel familiar, with looser typing and a different way of handling the page.
- **Offline storage:** `localStorage`, a built-in browser key-value store. No server or database is needed, and data lives on the user's device.
- **Dates:** JavaScript's built-in `Date` object, which reads the device clock and works offline.

## Suggested phases

1. **Static mockup (HTML/CSS only).** Build the screen with fake data: a list of streaks, each showing a name, a day count, and a "done today" button, plus an "add streak" form. Practice layout with flexbox and make it look decent on a phone-sized screen.
2. **Basic JavaScript.** Make the "add" form add items to the page, and make the button update a number. Nothing is saved yet. This is where DOM manipulation and events are learned.
3. **Data model.** Replace fake data with a JavaScript array of objects, like `{ id, name, completedDates: ["2026-10-18", "2026-10-19"] }`, and render the page from that array. The UI is a function of the data, which is the foundation of frameworks like React.
4. **Persistence.** Save and load the array with `localStorage` (using `JSON.stringify` and `JSON.parse`) so streaks survive a refresh.
5. **Streak logic.** Calculate the current streak by counting consecutive days backward from today. Decide on edge cases: if you haven't checked in yet today but did yesterday, is the streak still alive?
6. **Polish.** Add edit and delete, a longest-streak stat, maybe a calendar grid view, then make it an installable offline app (a PWA, using a manifest and service worker).

## Early design decision: store dates as strings

Store completed days as plain date strings like `"2026-10-19"`, not timestamps. Streaks are about calendar days, not moments in time, and strings avoid a classic bug where `toISOString()` converts to UTC and gives the wrong date for someone checking in late at night. Build the string from the local date parts (`getFullYear()`, `getMonth()`, `getDate()`) instead.

## How to use Claude on this project

- For phase 1, write the HTML and CSS yourself, then paste it in for review and improvement suggestions.
- When reaching JavaScript, ask for concepts explained by comparison to Python and C++.
- For the streak-counting algorithm, try it yourself first, then get help testing it against edge cases like skipped days, month boundaries, and daylight saving changes.
- Ask for line-by-line explanations before using any generated code, and verify everything by running it and checking the docs.

## Next step

Choose between having a starting HTML structure sketched for phase 1, or starting from a blank file and bringing an attempt for review.
