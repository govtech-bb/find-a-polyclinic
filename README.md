# Find a Polyclinic

An alpha prototype for the Government of Barbados. It helps a person find the polyclinic that serves their area, see what each one offers, and get there.

**Live for review:** https://find-a-polyclinic.netlify.app/
**Tracking issue:** [govtech-bb/projects#182](https://github.com/govtech-bb/projects/issues/182)

> This is an alpha prototype. Some of the data is still being confirmed with the Ministry of Health. Read "Data and what still needs confirming" below before sharing any detail as fact.

## What a person can do

- **Find their polyclinic by area.** Type a district or village and the finder shows which polyclinic serves it, based on the catchment areas.
- **See the nearest sites on a map.** Sort by distance and view every site on a map (Leaflet and OpenStreetMap).
- **Filter by service.** Narrow the list to the service they need, for example pharmacy, dental, antenatal care or a skin clinic.
- **Check clinic days.** Each site shows its weekly timetable of clinics and themed days.
- **Get details and directions.** Each site has its own page with the address, opening hours, phone numbers, services and a link to directions.

## The 12 sites

Eight polyclinics, one health and social services complex, and three outpatient clinics:

| Site | Parish |
|---|---|
| Sir Winston Scott Polyclinic | St. Michael |
| Branford Taitt Polyclinic | St. Michael |
| Edgar Cochrane Polyclinic | St. Michael |
| Eunice Gibson Polyclinic | St. Michael |
| Frederick "Freddie" Miller Polyclinic | St. George |
| David Thompson Health and Social Services Complex | St. John |
| Maurice Byer Polyclinic | St. Peter |
| Randal Phillips Polyclinic | Christ Church |
| St. Philip Polyclinic | St. Philip |
| St. Thomas Outpatient Clinic | St. Thomas |
| St. Andrew Outpatient Clinic | St. Andrew |
| St. Joseph Outpatient Clinic | St. Joseph |

## How it is built

A set of plain HTML files with inline CSS and vanilla JavaScript. No build step, no backend, no framework. Open any file in a browser and it runs.

```
index.html                         redirects to the entry page
find-a-polyclinic.html             entry / landing page
find-a-polyclinic/find.html        the finder (search, filter, map)
find-a-polyclinic/<clinic>.html    one page per site (12 sites)
polyclinics.json                   all the data the pages read
```

- Follows the alpha.gov.bb design language (GovBB colour tokens, Figtree).
- Leaflet 1.9.4 from the unpkg CDN, with OpenStreetMap tiles.
- Google Maps deep links for directions, so no API key is needed.

All the content lives in `polyclinics.json`, so changing a phone number, a service or a clinic day means editing that one file.

## Data and what still needs confirming

Data as of 26 October 2026. This is prototype data and must be confirmed with the Ministry of Health before launch.

- **Catchment areas.** Which polyclinic serves which area is worked out from the eight polyclinic catchment polygons used by the Ministry's environmental health forms, matched against place names from the GeoNames Barbados dataset (CC-BY 4.0) plus a set of hand-checked villages. Edgar Cochrane was not in that file and has a draft catchment that is being confirmed with the clinic.
- **Clinic days and themed days.** Each site's weekly timetable mixes unofficial 2023 content with clearly labelled example data added to show the pattern. Every day needs to be confirmed with the Ministry, and the example days replaced with real ones.
- **Services.** The standard service list is applied to each site. Which specialist services each site actually offers still needs confirming per clinic.
- **Foreign and visitor access.** Whether visitors can use the service, and at what cost, is still to be confirmed. This is tracked on [issue #182](https://github.com/govtech-bb/projects/issues/182).

## Deploying

The live site auto-deploys from `main` to Netlify (find-a-polyclinic.netlify.app). The publish directory is the repo root and there is no build command.

GitHub Pages is not enabled on this repo. To add a github.io URL as well, enable Pages to serve from `main` at the root.

## Licence

Crown copyright, Government of Barbados.
