# AquaRoute Karlsruhe

**Mobile GIS for hydration and blue-space wellness walks**  
KIT · Mobile GIS course project · 2026

[Open the live application](https://aquaroute-karlsruhe.web.app/)

## Germany web prototype

[Open AquaRoute Germany](https://aquaroute-germany.web.app/) · [Germany climate and walking map](https://aquaroute-germany.web.app/climate)

A separate nationwide web extension of the original project supports manual city exploration across Germany, community-mapped water access and refill/accessibility tags, and browser-local bookmarks. The cinematic interface includes current DWD station weather, weather animations, estimated day/night and sunlight, German holiday icons, moon phases, cloud-based stargazing forecasts and a dated meteor-shower calendar. The latest release adds mapped hiking tracks, nearby mapped washrooms, a 112 dialler shortcut, weather-based surface cautions and voluntary one-time approximate location sharing. The Germany-wide experimental climate map displays historical MODIS land-surface temperature; a separate Karlsruhe pilot combines an OpenStreetMap walking network with historical Landsat surface temperature. These features do not establish drinking-water availability or safety, heat-optimal navigation, or guaranteed astronomical visibility. The original Flutter source and Karlsruhe deployment remain unchanged.

## Overview

AquaRoute is a Flutter-based mobile GIS application for exploring water-related locations in Karlsruhe, Germany. It connects location-aware maps with personalised hydration and blue-space walking concepts, illustrating how geospatial information can support everyday environmental awareness and wellbeing.

## What the project demonstrates

- Interactive mapping of water-related places and urban blue spaces.
- Location-aware exploration and navigation support.
- Integration of geospatial data and an accessible cross-platform interface.
- Deployment as a browser-accessible Flutter web application.

The project relates to SDG 6 (Clean Water and Sanitation), SDG 3 (Good Health and Well-being) and SDG 11 (Sustainable Cities and Communities).

## Technical stack

| Component | Technology |
| --- | --- |
| Application | Flutter / Dart |
| Interactive maps | flutter_map and latlong2 |
| Location services | geolocator |
| Network requests | http |
| External links | url_launcher |
| Web hosting | Firebase Hosting |

## Conceptual workflow

1. User explores the map and relevant water-related locations.
2. Location services support context-aware interaction.
3. The application presents locations and navigation information through a map interface.

## Running locally

The repository's Dart SDK constraint is specified in `pubspec.yaml`; use a compatible Flutter installation with web support.

```bash
git clone https://github.com/Swathysuresh95/aqua-route.git
cd aqua-route
flutter pub get
flutter run -d chrome
```

The deployed web application is the quickest way to explore the project. Local setup may require browser permissions and current dependencies. For Flutter installation, refer to the [official documentation](https://docs.flutter.dev/).

## Repository structure

- `lib/` — Flutter application code
- `web/` — web-specific application files
- `test/` — test files
- `pubspec.yaml` — project configuration and dependencies
- `firebase.json` — hosting configuration

## Scope and limitations

This is an academic Mobile GIS project, not a medical or drinking-water safety advisory. Water-location data and routes may change, and the availability or suitability of specific water sources should be verified before use.

## Project profile

Swathy Suresh | Karlsruhe Institute of Technology (KIT)  
[Research portfolio](https://swathy-suresh-portfolio.web.app/) · [LinkedIn](https://www.linkedin.com/in/swathy-suresh-8179b0165/)
