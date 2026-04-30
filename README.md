# MapWorkout

A web app for tracking your daily running and cycling workouts on an interactive map. Drop a pin where you exercise, log the activity details, and see your workout history with calories burned automatically calculated from your weight and duration.

## Features

- Interactive map powered by [Leaflet](https://leafletjs.com/) — uses your browser's geolocation to center on your current position.
- Log running or cycling sessions with duration and bodyweight.
- Automatic calorie estimation per workout.
- Persistent workout list rendered in the sidebar.
- Clear-data control to reset stored sessions.
- Responsive layout for mobile and desktop.

## Tech Stack

- HTML, CSS, vanilla JavaScript — no build step.
- [Leaflet 1.9.3](https://leafletjs.com/) for maps.
- [Ionicons 5.5.2](https://ionic.io/ionicons) for icons.
- [Google Fonts — Montserrat](https://fonts.google.com/specimen/Montserrat).

## Project Structure

```
.
├── index.html          # Landing page (location-permission prompt)
├── app.html            # Main workout-tracking app
├── assets/             # Logo and favicon
├── scripts/
│   ├── script.js       # Logic for index.html
│   └── app.js          # Logic for app.html
└── styles/
    ├── style.css       # Landing-page styles
    ├── app.css         # App styles
    ├── queries.css     # Media queries for app.html
    └── queries(2).css  # Media queries for index.html
```

## Running Locally

The site is fully static, so any HTTP server works. From the project root:

```bash
# Python 3
python -m http.server 8000

# or Node
npx serve .
```

Then open `http://localhost:8000` in your browser. Allow location access when prompted.

> Note: opening the HTML files directly via `file://` will break the absolute asset paths (`/styles/...`, `/scripts/...`). Serve through HTTP instead.

## Credits

- Concept inspired by [Jonas Schmedtmann](https://twitter.com/jonasschmedtman).
- Built by Israel Destiny.

## License

Copyright © Israel Destiny. No part of this website may be used for commercial purposes.
