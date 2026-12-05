# Project Doraemon: A Secret Mission for Trishna
Plain HTML/CSS/JS. No backend, no tracking, no permissions requested. Music is generated in the browser (starts only after the first tap; mute button top-right).

## Run locally
Open `index.html` in a browser, or run `python3 -m http.server 8000` in this folder and visit http://localhost:8000. Test on your phone by opening the same address on your Wi-Fi.

## Publish with Netlify
1. Go to https://app.netlify.com/drop (free account).
2. Drag the whole `doraemon-surprise` folder onto the page.
3. Netlify gives you a random link like `https://playful-otter-4f2a9c.netlify.app`.

## Random-looking link
Site configuration > Change site name: use something neutral like `signal-x7k2q9`. The page title is just "Transmission", so link previews reveal nothing. Send the link with no context.

## Editing
Quiz answers/correct options: `Q` array in script.js (last number = index of the correct option). Letter text: index.html, `#letter`.
