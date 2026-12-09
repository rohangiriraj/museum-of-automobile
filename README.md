# The Marque Museum

A virtual museum of the automobile, built as a single web page. It's laid out like a real museum: wings by country, a room for each marque, and a placard for each car that explains what it is and why it matters — from the 1886 Benz Patent-Motorwagen to today's electric cars.

There are over 100 marques and more than 600 cars, each with its own short write-up, a photo, and a few key facts (engine, output, years made).

Beyond the wings and rooms, the museum has:

- **Guided tours**: nine curated routes that cross wings and decades (The Story of the Automobile in twelve cars, Le Mans winners, Formula One, People's Cars, Rally Legends, The Pursuit of Speed, Masterpieces of Design, The Electric Turn, Stars of the Screen). Each stop has a curator's note, and the exhibit page shows your place on the route.
- **A timeline** with a short wall text for every decade.
- **Cross-references** on each exhibit: the tours it appears on, and cars from other countries that were on the road at the same time.
- **Your visit**: exhibits you've seen are marked (stored only in your browser), and *Wander* takes you to one you haven't seen yet.
- Keyboard shortcuts: <kbd>/</kbd> to search, <kbd>←</kbd> <kbd>→</kbd> to walk a room or a tour.

## Opening it

There's no build step and nothing to install. Open `index.html` in any web browser and the whole museum loads — home page, search, every car's page, a timeline view, all of it.

If you want to serve it locally instead of opening the file directly, any simple local server works, for example:

```
python3 -m http.server
```

then visit the page in your browser.

## What's in the project

- **`index.html`** — the whole site. One file: the page, its styling, and every car and marque's details.
- **`images/`** — a photo for most cars, downloaded in advance so the site works offline. Where no free photo exists, the page draws a simple illustration instead.
- **`audio/`** — one quiet instrumental track for the optional "gallery music" toggle in the header.
- **`fetch_photos.py`** — the script that originally found and downloaded the photos in `images/`. You don't need to run it to use the site; it's there if you ever want to refresh or re-fetch the photos.

Inside `index.html`, `LOCAL_PHOTOS` holds the photos `fetch_photos.py` found (one per Wikipedia article), and `PHOTO_OVERRIDES` holds hand-picked replacements for exhibits where the article's lead image showed the wrong car, such as a later generation, a different model or a logo. The page uses an override first. `fetch_photos.py` only rewrites `LOCAL_PHOTOS`, so re-running it keeps the overrides. `TOURS` and `DECADES` hold the tour routes and timeline wall texts.

## About the photos

Every photo comes from Wikimedia Commons and is freely licensed (CC BY, CC BY-SA, CC0 or public domain). Each car's page credits its photographer and links back to the original on Commons. A handful of cars don't have a free photo available anywhere; those show a simple drawing instead, which was the plan from the start rather than a gap to fill in.

## About the music

The small toggle in the header plays a quiet jazz piano track in the background, off by default. It's in the public domain (CC0), credited in the footer. Browsers won't let a page play sound on its own, so it only starts once you click it.

## The writing

The history and facts on each placard were written for this project rather than copied from anywhere else.
