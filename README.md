# Toasty Events

Simple Event organizer — upcoming Toastmasters events, with registration links
and a contact-the-organizer form.

This repository hosts the public web pages on GitHub Pages: the events
page (`index.html`) and the manage-subscriptions page
(`unsubscribe.html`, reached via signed links in confirmation/reminder
emails). The pages are a static front end: event data, organizer
messages, and subscription changes go through the Toasty Events Google
Apps Script web app API, which reads the events spreadsheet and sends
email server-side. Organizer email addresses are never exposed to the
pages. Each event gets its own Google registration form (email + name);
the events page links straight to it.

The page previously lived inside Apps Script's HtmlService, which some
browsers (notably Safari) fail to render. Serving the same page from
GitHub Pages avoids that wrapper.
