# Ferry Panic

Draw a route for each ferry, dodge the others, and get everyone to the right island. Then six more boats arrive.

**Live site:** https://vadym-rogynskyi.github.io/ferry-panic/

![Screenshot of Ferry Panic](cover.jpg)

## What it does

- Draw paths with a finger or mouse
- Three kinds of boat with their own speeds and docks
- Traffic speeds up and night falls as you survive
- Near-miss warnings before a collision
- Best run saved

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
