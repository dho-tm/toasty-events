# Toasty Events

Simple Event organizer — upcoming Toastmasters events, with registration links
and a contact-the-organizer form.

This repository hosts the public web page on GitHub Pages. The page is a
static front end: event data and organizer messages go through the
Toasty Events Google Apps Script web app API, which reads the events
spreadsheet and sends organizer email server-side. Organizer email
addresses are never exposed to the page.

The page previously lived inside Apps Script's HtmlService, which some
browsers (notably Safari) fail to render. Serving the same page from
GitHub Pages avoids that wrapper.
