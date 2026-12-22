# Join

A Kanban task board built as a team project. Tasks can be created, assigned to contacts, split into subtasks
and moved between the columns by drag and drop.

This is a learning project of the Developer Akademie.

**Live:** https://join.denis-bode.de

## Features

- **Board:** Four columns (To do, In progress, Await feedback, Done) with drag and drop.
- **Tasks:** Title, description, due date, priority, category, assigned contacts and subtasks.
- **Contacts:** Create, edit and delete contacts that can be assigned to tasks.
- **Summary:** Overview of the open, urgent and finished tasks.
- **Login:** Sign up, log in or use the guest login to try everything without an account.
- **Own form validation:** The forms are checked in JavaScript, not by the browser.
- **Responsive:** Works from desktop down to 320 px.

## My part

Join was built by a team. My part was the connection to Firebase, the login and the contacts.

## Tech stack

- HTML and CSS
- JavaScript (multi-page application, no framework, no build step)
- Firebase Realtime Database, accessed through its REST interface with `fetch`
- JSDoc for the code documentation

## Getting started

1. Clone the repository:

   ```bash
   git clone https://github.com/DenisBode/Join.git
   cd Join
   ```

2. Create a Firebase Realtime Database and enter its URL in `firebase-config.js`:

   ```js
   const baseUrl = "https://YOUR-PROJECT-default-rtdb.europe-west1.firebasedatabase.app/";
   ```

3. Open `index.html` in the browser or serve the folder with a local server.

The database starts empty. Firebase creates the areas `tasks`, `contacts` and `users` with the first entry.

## Project structure

```text
index.html, signUp.html          Login and registration
summary_guest.html, board.html,
addTask.html, contacts.html      The areas of the app
help.html, legalNotice.html,
privacyPolicy.html               Help and legal pages
css/                             Global styles and one file per page
scripts/                         One script per page, api.js for the database, templates/
script.js                        Shared functions for all pages
assets/                          Images, fonts, templates
firebase-config.js               URL of the database
docs/                            Detailed documentation (German)
```

## Documentation

[docs/DOCUMENTATION.de.md](docs/DOCUMENTATION.de.md) describes the database structure, the REST calls, the
templates and the shared parts in detail (in German).

## Notes

- The app talks to the database without a Firebase login, so the database rules must allow reading and
  writing. Anyone who knows the URL can change the data. Do not store real or personal data.
- Passwords are stored in plain text. That is acceptable for this learning project only.

## Contact

- Portfolio: https://denis-bode.de
- LinkedIn: https://www.linkedin.com/in/denis-sven-bode-981b4223b
- GitHub: https://github.com/DenisBode
