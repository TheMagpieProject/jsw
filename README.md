# Pilot budget allocator

A single-page tool for dividing a fixed project budget across service areas.

Set the budget and the blended hourly rate; the rate decides how many hours the
budget buys. Move the sliders to allocate those hours across seven service
areas and read off the hours and dollars each one gets.

The starting shares are a point of departure, not a recommendation. Change them.

## Running it

`index.html` is self-contained — no build step, no dependencies, no network
calls. Open it directly, or serve the folder:

    python3 -m http.server

## Deploying

Settings → Pages → Deploy from a branch → `main` / `(root)`.
