# Airbnb Reviews Scraper: Python & JavaScript examples

Download the guest reviews of any Airbnb listing as JSON, CSV or Excel, with star ratings, English translations and host replies.

These examples use the [Airbnb Reviews Scraper](https://apify.com/knagymate/airbnb-reviews-scraper), a hosted Actor on Apify. You need a free Apify account and an API token; you don't have to host anything. The repository holds client examples only, the Actor itself runs on Apify.

> **Disclosure:** I am the author and maintainer of this Actor. This project is independent and is not affiliated with or endorsed by Airbnb.

## What you get

- Star rating, date and language of every review
- Review text as the guest wrote it (line breaks come as `<br/>`), plus the English translation Airbnb shows for reviews in other languages
- The host's reply, if there is one
- Average rating and number of ratings of the listing, next to every review
- Sort by most relevant, newest, highest or lowest rated, and stop at a cutoff date for scheduled runs

All fields are described in [FIELDS.md](FIELDS.md). [sample/sample.csv](sample/sample.csv) has 60 real rows. Names, IDs, profile links and reply texts of people are removed, dates are cut to the day and long texts are shortened.

## Who it is for

- **Hosts and property managers:** get new reviews of your listings every week and react to the low ratings
- **Competing hosts:** read what guests praise and criticize in similar listings nearby
- **Property investors:** check what guests say about homes in an area before you buy or rent one out
- **NLP and sentiment research:** pair original texts and English translations with a star rating as the label

## Quick start

Set your token first. You find it in the [Apify Console](https://console.apify.com/settings/integrations).

```bash
export APIFY_TOKEN=your_token
```

### Python

Needs Python 3.10 or newer: `apify-client` 3 doesn't install on older versions, such as the Python 3.9 that comes with macOS.

```bash
cd examples
pip install -r requirements.txt
python quickstart.py
```

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])

run_input = {
    "startUrl": "https://www.airbnb.com/rooms/14856729",
    "maxReviews": 20
}

# max_total_charge_usd stops the run before it can cost more than this.
run = client.actor("knagymate/airbnb-reviews-scraper").call(run_input=run_input, max_total_charge_usd=Decimal("0.50"))

for item in client.dataset(run.default_dataset_id).iterate_items():
    print(item.get("createdAt"), item.get("rating"), item.get("comment"))

print("Dataset ID for to_csv.py:", run.default_dataset_id)
```

### JavaScript

```bash
cd examples
npm install
node quickstart.js
```

```js
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });

const input = {
  startUrl: "https://www.airbnb.com/rooms/14856729",
  maxReviews: 20
};

// maxTotalChargeUsd stops the run before it can cost more than this.
const run = await client.actor('knagymate/airbnb-reviews-scraper').call(input, { maxTotalChargeUsd: 0.5 });

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const item of items) {
  console.log(item.createdAt, item.rating, item.comment);
}
```

### Save as CSV or Excel

```bash
python to_csv.py <dataset ID> results.csv
python to_csv.py <dataset ID> results.xlsx
```

## What it costs

You pay per result plus a small start fee. ~1,000 reviews ≈ $5.00 on the Free plan.

| Results | Free plan | Gold plan and above, about |
|---|---|---|
| 50 reviews | $0.25 | $0.10 |
| 1,000 reviews | $5.00 | $2.00 |
| 10,000 reviews | $50.00 | $20.00 |

Prices as of December 2026; the [Store page](https://apify.com/knagymate/airbnb-reviews-scraper) always shows the current ones. The examples stop at 50 reviews, and the quick start scripts also set a $0.50 limit per run.

## Use cases

Paste one of these inputs into the Actor's JSON input in Apify Console, or use it as the input in the scripts above. The dates are examples, so set your own.

| Use case | What it does | Input | Store |
|---|---|---|---|
| Read the newest reviews of a listing | The 50 newest reviews of one listing, here a well-known cabin in Aptos, California. | [latest-reviews.json](examples/latest-reviews.json) | [Run it](https://apify.com/knagymate/airbnb-reviews-scraper) |
| Monitor new reviews | Only reviews written on or after the cutoff date, newest first. Move the date forward on every scheduled run. | [monitor-new-reviews.json](examples/monitor-new-reviews.json) | [Run it](https://apify.com/knagymate/airbnb-reviews-scraper) |
| Find complaints | The lowest rated reviews first, so you read the problems without scrolling through the praise. | [find-complaints.json](examples/find-complaints.json) | [Run it](https://apify.com/knagymate/airbnb-reviews-scraper) |
| See what guests praise | The highest rated reviews first. Look for the words that come back, and use them in your own listing. | [what-guests-praise.json](examples/what-guests-praise.json) | [Run it](https://apify.com/knagymate/airbnb-reviews-scraper) |
| Read foreign reviews in English | A listing in Ohrid with guests from many countries. `comment` is the original text, `localizedComment` the English translation and `language` the original language. | [translated-reviews.json](examples/translated-reviews.json) | [Run it](https://apify.com/knagymate/airbnb-reviews-scraper) |
| Study how a host replies | A New York hotel that answers many of its reviews. Compare `rating` and `response` to see how it handles criticism. | [host-replies.json](examples/host-replies.json) | [Run it](https://apify.com/knagymate/airbnb-reviews-scraper) |

## FAQ

**Which links work?** The page of one listing, for example `https://www.airbnb.com/rooms/8357`. Links from country sites such as airbnb.co.uk or airbnb.hu work too. Search pages and host profiles don't.

**Can I scrape several listings?** One run reads one listing, so start a run for each. The rows don't contain the listing link, so note which run belongs to which listing.

**What are the limits?** `maxReviews` is the most reviews a run returns; it is 100 by default. With `cutoffDate` the order is always newest first and `sortBy` is ignored.

**Are category ratings such as cleanliness included?** Don't count on them. The field `ratingDetails` exists, but it was empty in all example runs in December 2026. The star rating of the review and the average of the listing are there.

**Which formats can I export?** JSON, CSV, Excel, XML, HTML and RSS from Apify Console or the API, or CSV and Excel with `to_csv.py`.

**How fresh is the data?** Every run reads the site when it starts, so the results show what was public at that moment. Schedule the Actor in Apify Console to keep a dataset current. The sample file is a fixed snapshot.

**Am I allowed to use the data?** The Actor returns publicly visible data. You are responsible for complying with the terms of Airbnb and with the privacy laws that apply to you, especially if you store fields marked as personal in FIELDS.md.

## Related Actors by the same author

- [Vacasa Reviews Scraper](https://apify.com/knagymate/vacasa-reviews-scraper): holiday home reviews with category ratings.
- [Hostelworld Reviews Scraper](https://apify.com/knagymate/hostelworld-reviews-scraper): hostel reviews with guest profiles.
- [Turo Vehicle Listings Scraper](https://apify.com/knagymate/apify-turo-scraper): rental car listings and prices on Turo.

## License

The example code is available under the [MIT license](LICENSE). The license does not cover the sample data in `sample/` or the Apify Actor itself. Sample data is included only to show the output format.
