# TravelsApp

A Flutter app for browsing trips: a categories screen, the trips inside a category, a filter screen, a favourites list and a detail screen per trip. The data is written into the app, so it runs with no backend.

> The code lives on the `master` branch. `main` only holds this README.

## What's in it

- **Categories screen** with a grid of trip categories.
- **Trips per category**, each row with its picture, title and price.
- **Filter screen** to narrow the trips.
- **Favourites screen**: trips are added and removed from the app's top-level state, so the choice survives navigation within the session.
- **Trip details** screen for a single trip.
- **Drawer** to move between the screens.

## How it's built

- `lib/app_data.dart` holds the categories and the trips, and `lib/models/` the two models (`Category`, `Trip`).
- Widgets are in `lib/widget/` and the screens in `lib/screans/`, with the favourites list kept in the `State` of the root widget.
- Plain Flutter, no state management package.

## Run it

```bash
flutter pub get
flutter run
```

The `Screenshot*.png` files and the screen recording in the root show the app running.
