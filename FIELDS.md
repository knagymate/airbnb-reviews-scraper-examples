# Output fields of the Airbnb Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `id` | string | Review ID | **personal** |
| `createdAt` | string | Review Creation Date | `2026-12-21 16:28:52+00:00` |
| `comment` | string | Review Comment | `Samotný hotel pekný, čistý. Izby fajn. Na recepcii milí…` |
| `localizedComment` | string | Localized/Translated Review Comment | `The hotel itself is nice and clean. The rooms are nice.…` |
| `response` | string | Host Response to Review | **personal** |
| `localizedResponse` | string | Localized/Translated Host Response | **personal** |
| `language` | string | Review Language | `sk` |
| `rating` | number | Review Rating | `4` |
| `reviewerName` | string | Name of the Reviewer | **personal** |
| `revieweeName` | string | Name of the Reviewee (Host) | **personal** |
| `ratingAverage` | number | Average Rating of the Listing | `4.67` |
| `ratingCount` | integer | Total Number of Ratings | `560` |
| `ratingDetails` | array | Detailed Rating Breakdown by Category |  |
| `ratingDetails[].rating` | number | Rating Value |  |
| `ratingDetails[].category` | string | Rating Category |  |
