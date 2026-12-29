# YFP-UK-Landing-Page

International and UK landing page for YourFootprint, **www.yourfootprint.uk** (set in `CNAME`). It is the hub: its region tiles link to the CO2e tool of each country, at `https://<country>.co2e.yourfootprint.uk` (for example `https://dk.co2e.yourfootprint.uk`).

## Structure

Static site with no build step.

- `index.html`: the landing page, with its layout styles and script inside the file
- `style.css`: base stylesheet, identical in all four country repos
- `assets/translations.js`: the text in every language
- `assets/`: images, icons and flags
- `demo/`: clickable demo of the mobile profile, titled "YFP Uganda" and not indexed by search engines
- `indexOLD.html`: the previous version, not linked from the site

## Languages

Ten languages: English, Danish, Swedish, Dutch, Urdu, Hindi, Swahili, Luganda, Bemba and Hausa. English is the default (`DEFAULT_LANG` in `index.html`). Text changes are made in `translations.js`. Luganda, Bemba and Hausa are marked `needsReview` and should be checked by a native speaker.

## The four country sites

`YFP-UK-Landing-Page`, `YFP-DK-Landing-Page`, `YFP-UG-Landing-Page` and `YFP-ZM-Landing-Page` share one template but are separate repos. A change to the shared design has to be made in each. Names of ministries, authorities and official roles are checked for each country, in English too, and are not copied from one site to another.

## Run locally

There is no build step. From the repo folder:

```
python -m http.server 8000
```

Then open `http://localhost:8000`.
