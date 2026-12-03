# World public services — contact directory

One record per country: the telephone numbers a person can dial to reach a **public emergency
service**, the **ISO 3166** code that joins the row to OpenStreetMap places by country, and the note
the source printed beside the numbers.

This folder is the whole dataset. It has no dependency on the app: it can be published as its own
repository, read by any client, or joined to a map.

## Files

| Path | What it is |
| --- | --- |
| `directory.json` | The country dataset. Generated — do not hand-edit. |
| `verification.json` | The authority reads, authored by hand and merged in on every build. |
| `cities.json` | The municipal lines, authored by hand. |
| `tree/` | The same list cut by country and city, built from the three files above and the mirror's city list. |
| `cities-near.json` | The 170 cities with their mirror point and local lines, for the nearest-city lookup and the worldwide search. |
| `NOTICE.md` | Attribution and licence. |
| `README.md` | This page. |

Built by `node scripts/fetch-public-services.mjs` (countries) and
`node scripts/build-public-services-tree.mjs` (the cut) in the parent repository.

## Shape

```json
{
  "meta": {
    "schema": "civic-perks.public-services/1",
    "generatedAt": "2026-12-03",
    "counts": { "countries": 251, "numbers": 536, "withoutIso": 9, "withoutServices": 4, "checked": 34 },
    "sources": [ … ],
    "verification": { "status": "secondary", "rule": "…", "next": "…" },
    "unmatched": [ … ],
    "withoutServices": [ … ]
  },
  "countries": [
    {
      "name": "France",
      "iso2": "FR",
      "iso3": "FRA",
      "region": "Europe",
      "services": [
        { "kind": "police", "number": "17", "asPrinted": "17" },
        { "kind": "ambulance", "number": "112", "asPrinted": "112 or 15" }
      ],
      "notes": "Deaf FAX/SMS – 114 ; Hotline for beaten children – 119 ; …",
      "verification": {
        "status": "checked",
        "sources": ["https://digital-strategy.ec.europa.eu/en/policies/112"],
        "note": "112 reaches police, fire and ambulance; 15, 17, 18 and 114 remain in use."
      }
    }
  ]
}
```

### Country fields

| Field | Meaning | Rule |
| --- | --- | --- |
| `name` | The country as the source names it | Unique in the file |
| `iso2`, `iso3` | ISO 3166 alpha-2 and alpha-3 | `null` when the source name could not be matched; never guessed |
| `region` | ISO region (`Europe`, `Asia`, `Africa`, `Americas`, `Oceania`) | `null` when the row has no ISO match |
| `services` | The dialable numbers | See below |
| `notes` | What the source wrote beside the numbers | Text, never parsed into a service |
| `verification` | The row's standing | `{ status, sources?, note? }` — `checked` only when an authority was read |

### Service fields

| Field | Meaning |
| --- | --- |
| `kind` | `police`, `ambulance` or `fire` — the column the number was printed in |
| `number` | Digits only, 2–6 long, so it can be dialled and compared |
| `asPrinted` | The whole cell it was read from, for auditing |

**A cell that is prose is a note, not a number.** This is deliberate: a sentence like
*"911 redirects to 112 on telephones at the air base"* must never become two services. When a row's
only cells are prose, the country keeps its note and no service, and it is listed in
`meta.withoutServices`. Four rows are in that state today (Antarctica, Niue, Tokelau, Venezuela).

## Where the data comes from

| Source | What it gives | Licence |
| --- | --- | --- |
| [List of emergency telephone numbers](https://en.wikipedia.org/wiki/List_of_emergency_telephone_numbers) (Wikipedia) | Country, police, ambulance, fire, other numbers | CC BY-SA 4.0 |
| [ISO 3166 Countries with Regional Codes](https://github.com/lukes/ISO-3166-Countries-with-Regional-Codes) | Country names, alpha-2, alpha-3, region | Public domain (ISO codes) |

Both are public compilations, so a row that no one has checked against an authority says
`"verification": { "status": "secondary" }`. It is a starting point that is honest about itself, not a
national register.

### The verification layer

`verification.json` is authored by hand and merged into each country by the generator, so rebuilding
the numbers can never erase a check. **34 countries are `checked`**: every EU member state against the
European Commission's 112 page, plus Brazil (gov.br), Canada (CRTC), China (a municipal government
table and gov.cn), India (Ministry of Home Affairs / 112.gov.in), Israel (gov.il), the United States
(FCC) and Vietnam (GOV.UK travel advice). Each entry names the page and the date it was read, and
keeps the exception it found — Nunavut has no 911 line, Vietnam's numbers are operated in Vietnamese
only.

### The next verification, named

[ITU-T E.129 important numbers](https://www.itu.int/net/itu-t/inrdb/e129_important_numbers.aspx)
publishes 1,160 national-only numbers with the service category, the assignment and the date each was
last updated. It is the authority to check a row against before a surface shows it as verified. Its
table is rendered through a postback grid, so it is a per-country check rather than one download —
which is exactly why the checked values belong in this file, not in fetched prose.

Every row keeps the number the source printed. A cell the source left empty is empty here. No number
is measured, inferred or filled in.

## The city cut

`tree/` is the same data at the granularity the
[OpenStreetMap mirror](https://github.com/Civic-Perks/civic-perks-osm-mirror) publishes the world in,
so a reader can fetch a city instead of a country:

| Path | What one holds |
| --- | --- |
| `tree/index.json` | Counts, and every country and city with its number counts |
| `tree/countries/<ISO>.json` | The country's numbers and the ids of the mirror's cities in it |
| `tree/cities/<id>.json` | One city: its country's numbers (`scope: country`) and its own municipal lines |

```json
{
  "id": "barcelona",
  "qid": "Q1492",
  "name": "Barcelona",
  "country": { "code": "ES", "name": "Spain" },
  "services": [{ "kind": "police", "number": "112", "asPrinted": "112", "scope": "country" }],
  "local": [
    { "kind": "information", "number": "010", "asPrinted": "010", "note": "Municipal information, 07:00–23:00." },
    { "kind": "social", "number": "900703030", "asPrinted": "900 703 030", "note": "CUES, 24 h." }
  ],
  "verification": { "status": "checked", "checkedAt": "2026-12-03", "sources": [ … ] }
}
```

**170 cities across 113 countries.** A city never invents a number: it inherits its country's,
marked `scope: country`, or cites the page that states the local one. A city with no local line says
`country-only`. Four cities have local lines today, each read from the city's own page:

| City | Local line | What the authority says |
| --- | --- | --- |
| Madrid | `092`, `010` | The city's police emergency line, 24 h, and Línea Madrid, free and 24 h |
| Barcelona | `010`, `900 703 030` | Information 07:00–23:00; the social emergency centre. 092 and 080 were replaced by 112 in 2021 |
| London | `101` | The Met's non-emergency line (999 stays the emergency number) |
| São Paulo | `156`, `153`, `199` | City services 24 h; municipal guard; municipal civil defence |

Caracas is the one city with no number at all, because Venezuela's country row is note-only: an
empty source stays empty rather than being filled to look complete.

`cities-near.json` is the same 170 cities with the mirror's point and their local lines, cut down
for a lookup: an app asks for the nearest city inside 50 km, or searches the list by name.

## Joining to OpenStreetMap

`iso2` is the key: the place lookups already served by this project filter by country code, so a
country's row pairs with the places inside it without storing a boundary id, a polygon or a
coordinate. Nothing here describes a person, a building or a street.

## Refresh

```bash
node scripts/fetch-public-services.mjs          # rewrite directory.json from the two sources
node tests/public-services.mjs                  # the contract above, offline
```

The generator prints the country and number counts and every name it could not match to an ISO code,
so an unmatched country is visible in the build log instead of disappearing.

## Published

The dataset is live at
[**Civic-Perks/civic-perks-public-services**](https://github.com/Civic-Perks/civic-perks-public-services)
(public), and the file is readable straight from the CDN:

```
https://raw.githubusercontent.com/Civic-Perks/civic-perks-public-services/main/directory.json
```

To publish an update, push the same files again — `README.md`, `NOTICE.md`, `directory.json`,
`verification.json`, `cities.json` and the `tree/` folder:

```bash
git clone git@github.com:Civic-Perks/civic-perks-public-services.git /tmp/cpps
cp -r README.md NOTICE.md directory.json verification.json cities.json cities-near.json tree /tmp/cpps/
cd /tmp/cpps && git add . && git commit -m "Refresh the public services directory" && git push
```

## What this is not

- Not a replacement for the emergency number itself. A directory cannot place a call.
- Not a verified national record, and not an endorsement of any service listed.
- Not a list of organisations, staff, emails or addresses: numbers only, and only public services.
- Not personal data. There is no name, account, position or device in the file.
