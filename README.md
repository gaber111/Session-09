# Session 09 — Facebook login page layout

Session 9 CSS layout exercise: rebuild the Facebook login screen with plain HTML and CSS.

## What the page does

A single page that reproduces the Facebook sign-in screen: the blue brand block with the logo and tagline on one side, and the white login card on the other. The layout is built with Flexbox and the card contains the email/password fields, the login button, the "Forgotten password?" link and a divider above the "Create new account" button.

## Screenshot

![Session 09 page](screenshot.jpg)

## Tech used

HTML5, CSS3 (Flexbox). No framework, no JavaScript.

## How to open it

Open `index.html` in any modern browser. Nothing to install and no build step.
The Bootstrap stylesheets and scripts are kept inside the repository, so the page also works offline.
Some sessions need an HTTP server instead of a double click (the Bootstrap JavaScript is an ES module, which browsers block on `file://`); in that case run `python3 -m http.server` in the folder and open `http://localhost:8000`.

## File structure

```
index.html — page markup
css/Style.css — all styling
img/4lCu2zih0ca.svg — logo artwork
NOTES.pdf — written notes for the session
OUTPUT.pdf — rendered output
```

## Notes

Written as part of the Creativa Front-End course, Bootstrap track.
