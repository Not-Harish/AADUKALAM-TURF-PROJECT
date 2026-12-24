# AADUKALAM

AADUKALAM is a static website prototype for browsing cricket turf facilities in Chennai. It presents turf listings with photos, locations, and sample star ratings.

## Run the project

There is no build step or dependency installation required.

### Option 1: Open the HTML file

Open `final.html` in a web browser. In VS Code, you can also open the `AADUKALAM` folder, right-click `final.html`, and choose **Open with Live Server** if you have the Live Server extension installed.

### Option 2: Start a local server

From the folder containing this README, run:

```powershell
python -m http.server 8000
```

Then open [http://localhost:8000/final.html](http://localhost:8000/final.html) in your browser. Stop the server with `Ctrl+C`.

## Project files

- `final.html` — Main turf listings page, with a location search field and sample ratings.
- `decor.css` — Styling used by the main listings page.
- `style.css` — Stylesheet used by the earlier listing-page versions.
- `home.html` — Earlier listing-page version with hourly-rate sliders.
- `updated home.html` — Another earlier version with duration and price calculation examples.
- `base.html` — Separate cricket-player image carousel page.
- `xdev.css` and `xdev.js` — Carousel styling and previous/next controls.
- Image files (`.jpg`, `.jpeg`, `.png`, `.webp`, and `.avif`) — Local turf and player images used by the pages.

## Technologies

- HTML
- CSS
- Vanilla JavaScript

The project has no backend or database. Turf details and ratings are written directly into the HTML. Booking buttons are visual placeholders and do not submit or save bookings. Some pages load Font Awesome from a CDN, so an internet connection may be needed for those icons.
