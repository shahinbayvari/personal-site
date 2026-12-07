# Shahin Bayvari · personal site

My personal website: a hand-written, responsive one-page site in plain HTML and CSS, with no JavaScript, no frameworks and no trackers.

**Live:** https://shahinbayvari.github.io

## Run it locally

```bash
git clone https://github.com/shahinbayvari/shahinbayvari.github.io.git
cd shahinbayvari.github.io
python3 -m http.server 8000
```

Then open http://localhost:8000. The custom 404 page only appears on the live site, because GitHub Pages serves it; the local server shows its own error page.

## What's inside

```
index.html       the page: about, skills and project cards
404.html         the "page not found" page
css/style.css    all the styling, colours in custom properties
assets/          the favicon
.nojekyll        tells GitHub Pages to serve the files as they are
```

Built as module ab01 of [AI Builder](https://github.com/shahinbayvari/ai-builder), my learning path from integration developer to AI automation builder.
