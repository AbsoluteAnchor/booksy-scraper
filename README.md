[Booksy Scraper](https://apify.com/parseforge/booksy-scraper?fpr=data)

![ParseForge Banner](https://images.apifyusercontent.com/RHzPvdHJ2joNXJHSWjeziGDTOTaycOsfmbNq9q8ZVRM/w:1800/cb:1/aHR0cHM6Ly9yYXcuZ2l0aHVidXNlcmNvbnRlbnQuY29tL1BhcnNlRm9yZ2UvYXBpZnktYXNzZXRzL21haW4vYmFubmVyLmpwZw.webp)

# 💇 Booksy Beauty & Wellness Scraper

🚀 Scrape beauty and wellness providers from Booksy. Get salon names, ratings, reviews, services with prices, hours, contact info, amenities, and location data. Search by service type and city with detail enrichment.

🕒 Last updated: 2026-04-23

Whether you're a marketing agency building lead lists, a competitor analyzing pricing, or a researcher studying the beauty industry, this scraper delivers comprehensive salon and barber data from Booksy's marketplace.

The Booksy Scraper collects beauty and wellness providers with ratings, reviews, services, prices, hours, contact info, amenities, and location data. Search by service type and city with optional detail enrichment for 30+ fields per business.

|  |  |
| --- | --- |
| **Target Audience** | Marketing agencies, beauty industry analysts, franchise planners, salon owners |
| **Primary Use Cases** | Lead generation, pricing analysis, market research, competitive intelligence |

---

## 📋 What Does It Do

This tool collects beauty and wellness provider data from Booksy, supporting search by service type and city. It delivers:

- 💇 **Business profiles** - names, ratings, reviews, categories, and cover images
- 💰 **Service pricing** - top services with prices and durations
- 📍 **Location data** - addresses, cities, states, zip codes, and lat/lon coordinates
- 📞 **Contact info** - phone, website, email, Facebook, and Instagram links
- 🕐 **Operating hours** - daily open/close times
- ✨ **Amenities** - parking, wheelchair access, credit cards, and more

---

## 🎬 How to Use the Booksy Scraper - Full Demo

🚧 Demo video coming soon

---

## ⚙️ Input

To start collecting beauty provider data, simply fill in the input form:

| Field | Type | Description |
| --- | --- | --- |
| **Search Query** | String | Type of business to search for (e.g. barber, hair salon, nail salon, spa). |
| **Location** | String | City or area to search in (e.g. New York, Los Angeles, Chicago). |
| **Max Items** | Integer | Free users: Limited to 10 items (preview). Paid users: Optional, max 1,000,000. |
| **Include Business Details** | Boolean | Fetch additional details: phone, website, social links, hours, services, amenities. Slower but more complete. |

**Example 1: Search for barbers in New York**

```
{
    "searchQuery": "barber",
    "location": "New York",
    "maxItems": 100,
    "includeDetails": true
}
```

**Example 2: Search for spas in Los Angeles**

```
{
    "searchQuery": "spa",
    "location": "Los Angeles",
    "maxItems": 50
}
```

> ⚠️ Free users are limited to 10 items per run. [Sign up for a paid plan](https://console.apify.com/sign-up?fpr=vmoqkp) to collect up to 1,000,000 items.

---

## 📊 Output

After the Actor finishes its run, you'll get a dataset with the output. You can download results as Excel, HTML, XML, JSON, or CSV.

### 🧾 Output Schema

| Field | Type | Description |
| --- | --- | --- |
| imageUrl | String | Business cover image URL |
| name | String | Business name |
| url | String | Booksy business page URL |
| address | String | Street address |
| city | String | City name |
| state | String | State code |
| reviewsCount | Number | Total number of reviews |
| reviewsStars | Number | Average star rating |
| phone | String | Phone number |
| website | String | Business website URL |
| topServices | Array | Top services with name, price, and duration |
| openHours | Object | Daily open/close times |
| scrapedAt | String | Timestamp of data collection |

### 📦 Sample Output

**Sample 1:**

```
{
    "imageUrl": "https://d2zdpiztbgorvt.cloudfront.net/...",
    "name": "Premium Cuts Barbershop",
    "url": "https://booksy.com/en-us/...",
    "address": "123 Main St",
    "city": "New York",
    "state": "NY",
    "reviewsCount": 342,
    "reviewsStars": 4.9,
    "phone": "+1-212-555-0123",
    "website": "https://premiumcuts.com",
    "topServices": [
        {"name": "Classic Haircut", "price": 35, "duration": 30},
        {"name": "Beard Trim", "price": 20, "duration": 15}
    ],
    "openHours": {"Monday": "9:00 - 19:00", "Tuesday": "9:00 - 19:00"},
    "scrapedAt": "2026-04-08T12:00:00.000Z"
}
```

**Sample 2:**

```
{
    "imageUrl": "https://d2zdpiztbgorvt.cloudfront.net/...",
    "name": "Glow Beauty Spa",
    "url": "https://booksy.com/en-us/...",
    "address": "456 Broadway",
    "city": "New York",
    "state": "NY",
    "reviewsCount": 218,
    "reviewsStars": 4.7,
    "topServices": [
        {"name": "Full Body Massage", "price": 90, "duration": 60},
        {"name": "Facial Treatment", "price": 65, "duration": 45}
    ],
    "scrapedAt": "2026-04-08T12:00:00.000Z"
}
```

**Sample 3:**

```
{
    "imageUrl": "https://d2zdpiztbgorvt.cloudfront.net/...",
    "name": "Nail Art Studio",
    "url": "https://booksy.com/en-us/...",
    "address": "789 5th Ave",
    "city": "New York",
    "state": "NY",
    "reviewsCount": 156,
    "reviewsStars": 4.8,
    "topServices": [
        {"name": "Gel Manicure", "price": 45, "duration": 45},
        {"name": "Pedicure", "price": 55, "duration": 60}
    ],
    "scrapedAt": "2026-04-08T12:00:00.000Z"
}
```

---

## ✨ Why Choose the Booksy Scraper?

| Benefit | Description |
| --- | --- |
| ⚡ **Batch collection** | Collect hundreds of providers at once instead of browsing one at a time |
| 💰 **Service pricing** | Service names, prices, and durations included |
| 📞 **Contact details** | Phone, website, email, and social media links |
| 📍 **Location data** | Full addresses with coordinates for mapping |
| 📁 **Structured output** | Export to JSON, CSV, or Excel for immediate analysis |
| 🔄 **Automated scheduling** | Set up weekly or monthly monitoring |
| 🎯 **No coding required** | Point-and-click interface that anyone can use |

---

## 📈 How Does It Compare?

| Feature | Our Tool | Manual Website Browsing |
| --- | --- | --- |
| Batch collection | ✅ Hundreds of providers | ❌ One at a time |
| Service pricing | ✅ All services per business | ⚠️ Click each one |
| Contact details | ✅ Phone, website, social | ⚠️ Scattered across pages |
| Structured output | ✅ JSON, CSV, Excel | ❌ HTML pages |
| Automated scheduling | ✅ Weekly/monthly monitoring | ❌ Manual visits |

---

## 🚀 How to Use

1. **Sign Up** - [Create a free account w/ $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes)
2. **Find the Scraper** - Search for "Booksy Scraper" in the Apify Store
3. **Set Input** - Enter your search query, location, and detail preferences
4. **Run It** - Click "Start" and let it collect your data
5. **Download Data** - Get your results in the "Dataset" tab as CSV, Excel, or JSON

**No Technical Skills Required:** Everything is point-and-click

---

## 💼 Business Use Cases

**Marketing Agencies and Sales Teams:**

- Build targeted lead lists of salons and barbers by city
- Find business contact information for outreach campaigns
- Identify high-rated businesses for partnership opportunities

**Industry Analysts and Franchise Planners:**

- Compare service prices across competitors in any area
- Analyze beauty industry trends by location and service type
- Identify market density and gaps in coverage for franchise planning

---

---

## ✨ Why choose this Actor

|  | Capability |
| --- | --- |
| 🎯 | **Built for the job.** Scoped specifically to this data source so you skip the parser engineering entirely. |
| 🔖 | **Structured output.** Clean, typed fields ready for analysis, dashboards, or downstream pipelines. |
| ⚡ | **Fast.** Optimized request patterns return results in seconds, not minutes. |
| 🔁 | **Always fresh.** Every run pulls live data, so the dataset reflects the source as of run time. |
| 🌐 | **No infra to manage.** Apify handles proxies, retries, scaling, scheduling, and storage. |
| 🛡️ | **Reliable.** Battle-tested across many runs and edge cases, with graceful error handling. |
| 🚫 | **No code required.** Configure in the UI, run from CLI, schedule via cron, or call from any language with the Apify SDK. |

> 📊 Production-grade structured data without the engineering overhead of building and maintaining your own scraper.

---

## 📈 How it compares to alternatives

| Approach | Cost | Coverage | Refresh | Filters | Setup |
| --- | --- | --- | --- | --- | --- |
| **⭐ Booksy Beauty & Wellness Scraper** *(this Actor)* | $5 free credit, then pay-per-use | Full source coverage | **Live per run** | Source-native filters supported | ⚡ 2 min |
| Build your own scraper | Engineering hours | Full once built | Whenever you maintain it | Custom code | 🐢 Days to weeks |
| Paid managed APIs | $$$ monthly | Vendor-defined | Live | Vendor-defined | ⏳ Hours |
| Third-party data dumps | Varies | Subset, often stale | Periodic | None | 🕒 Variable |

Pick this Actor when you want broad coverage, server-side filtering, and no pipeline maintenance.

---

## 🚀 How to use

1. 📝 **Sign up.** [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=vmoqkp) (takes 2 minutes).
2. 🌐 **Open the Actor.** Go to the Booksy Beauty & Wellness Scraper page on the Apify Store.
3. 🎯 **Set input.** Configure the input fields in the form (or paste a JSON), then set `maxItems`.
4. 🚀 **Run it.** Click **Start** and let the Actor collect your data.
5. 📥 **Download.** Grab your results in the **Dataset** tab as CSV, Excel, JSON, or XML.

> ⏱️ Total time from signup to downloaded dataset: **3-5 minutes.** No coding required.

---

## 💼 Business use cases

| ### 📊 Data & Analytics     - Build trend reports and dashboards from live source data - Feed BI tools, warehouses, and ML pipelines with structured records - Run periodic snapshots to track changes over time - Compare segments, regions, or categories with consistent fields | ### 🏢 Operations & Strategy     - Monitor competitor moves, pricing, and inventory shifts - Build internal directories and lookup tools backed by current data - Power workflows that depend on fresh source records - Cut manual data-gathering time from hours to minutes |
| --- | --- |
| ### 🎯 Marketing & Growth     - Identify market opportunities and trending topics - Research target audiences and customer personas at scale - Power lead-generation pipelines with verified records - Track sentiment, reviews, or social signals over time | ### 🛠️ Engineering & Product     - Prototype features that need real-world data without owning a crawler - Replace fragile in-house scrapers with a managed Actor - Wire datasets into your apps via the Apify API or webhooks - Skip the proxy, retry, and parsing maintenance entirely |

---

## 🌟 Beyond business use cases

Data like this powers more than commercial workflows. The same structured records support research, education, civic projects, and personal initiatives.

| ### 🎓 Research and academia     - Empirical datasets for papers, thesis work, and coursework - Longitudinal studies tracking changes across snapshots - Reproducible research with cited, versioned data pulls - Classroom exercises on data analysis and ethical scraping | ### 🎨 Personal and creative     - Side projects, portfolio demos, and indie app launches - Data visualizations, dashboards, and infographics - Content research for bloggers, YouTubers, and podcasters - Hobbyist collections and personal trackers |
| --- | --- |
| ### 🤝 Non-profit and civic     - Transparency reporting and accountability projects - Advocacy campaigns backed by public-interest data - Community-run databases for local issues - Investigative journalism on public records | ### 🧪 Experimentation     - Prototype AI and machine-learning pipelines with real data - Validate product-market hypotheses before engineering spend - Train small domain-specific models on niche corpora - Test dashboard concepts with live input |

## 🤖 Ask an AI assistant about this scraper

Open a ready-to-send prompt about this ParseForge actor in the AI of your choice:

- 💬 [**ChatGPT**](https://chat.openai.com/?q=How%20do%20I%20use%20the%20Booksy%20Business%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🧠 [**Claude**](https://claude.ai/new?q=How%20do%20I%20use%20the%20Booksy%20Business%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🔍 [**Perplexity**](https://perplexity.ai/search?q=How%20do%20I%20use%20the%20Booksy%20Business%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)
- 🅒 [**Copilot**](https://copilot.microsoft.com/?q=How%20do%20I%20use%20the%20Booksy%20Business%20Scraper%20by%20ParseForge%20on%20Apify%3F%20Show%20me%20input%20examples%2C%20output%20fields%2C%20common%20use%20cases%2C%20and%20how%20to%20integrate%20it%20into%20a%20workflow.)

## ❓ Frequently Asked Questions

### 💳 Do I need a paid Apify plan to run this actor?

No. You can start right now on the free Apify plan, which includes **$5 in free monthly credit**. That is enough to run this actor several times and explore the output before committing to anything. Paid plans unlock higher limits, more concurrent runs, and larger datasets. [Create a free Apify account here](https://console.apify.com/sign-up?fpr=vmoqkp) to get started.

### 🚨 What happens if my run fails or returns no results?

Failed runs are not charged. If the source site changes, proxies get rate-limited, or a specific input matches nothing, re-run the actor or open our [contact form](https://tally.so/r/BzdKgA) and we will investigate. You can also check the run log in the Apify console to see why the run stopped.

### 📏 How many items can I scrape per run?

Free users are limited to **10 items per run** so you can preview the output and confirm the actor works for your use case. Paid users can raise `maxItems` up to **1,000,000** per run. [Upgrade here](https://console.apify.com/sign-up?fpr=vmoqkp) if you need full scale.

### 🕒 How fresh is the data?

Every run fetches live data at the moment of execution. There is no cache or delay: the records you get reflect what the source returned at that moment. Schedule the actor to maintain a rolling snapshot of the data you need.

### 🧑‍💻 Can I call this actor from my own code?

Yes. Apify exposes every actor as a REST endpoint and ships first-class SDKs for [Node.js](https://docs.apify.com/sdk/js) and [Python](https://docs.apify.com/sdk/python). You can start a run, read the dataset, and handle webhooks from your own app in a few lines. All you need is your Apify API token.

### 📤 How do I export the data?

Every Apify dataset can be downloaded in one click from the console as CSV, JSON, JSONL, Excel, HTML, XML, or RSS. You can also pull results programmatically via the [Apify API](https://docs.apify.com/api/v2) or stream them into BigQuery, S3, and other destinations through built-in integrations.

### 📅 Can I schedule the actor to run automatically?

Yes. Use the Apify scheduler to run the actor on any cadence, from hourly to monthly. Results are saved to your dataset and can be delivered to webhooks, email, Slack, cloud storage, or automation tools such as Zapier and Make.

---

## 🔌 Automating Your Workflows

For advanced users who want to automate this process, you can control the scraper programmatically with the Apify API.

- **Node.js**: Install the apify-client NPM package
- **Python**: Use the apify-client PyPI package
- See the [Apify API reference](https://docs.apify.com/api/v2) for full details

## 🔌 Integrate Booksy Scraper with any app

Last but not least, Booksy Scraper can be connected with almost any cloud service or web app thanks to [integrations](https://apify.com/integrations) on the Apify platform.

These include:

- [Make](https://docs.apify.com/platform/integrations/make) - Automate lead generation workflows
- [Zapier](https://docs.apify.com/platform/integrations/zapier) - Sync provider data to your CRM
- [Slack](https://docs.apify.com/platform/integrations/slack) - Notify your team of new data
- [Airbyte](https://docs.apify.com/platform/integrations/airbyte) - Build data pipelines
- [GitHub](https://docs.apify.com/platform/integrations/github) - Version control integration
- [Google Drive](https://docs.apify.com/platform/integrations/drive) - Export to spreadsheets

Alternatively, you can use webhooks to carry out an action whenever an event occurs, e.g. get a notification whenever Booksy Scraper successfully finishes a run.

---

## 🔌 Integrate with any app

Booksy Beauty & Wellness Scraper connects to any cloud service via [Apify integrations](https://apify.com/integrations):

- [**Make**](https://docs.apify.com/platform/integrations/make) - Automate multi-step workflows
- [**Zapier**](https://docs.apify.com/platform/integrations/zapier) - Connect with 5,000+ apps
- [**Slack**](https://docs.apify.com/platform/integrations/slack) - Get run notifications in your channels
- [**Airbyte**](https://docs.apify.com/platform/integrations/airbyte) - Pipe results into your warehouse
- [**GitHub**](https://docs.apify.com/platform/integrations/github) - Trigger runs from commits and releases
- [**Google Drive**](https://docs.apify.com/platform/integrations/drive) - Export datasets straight to Sheets

You can also use webhooks to trigger downstream actions when a run finishes. Push fresh data into your product backend, or alert your team in Slack.

---

## 🔗 Recommended Actors

Looking for more data collection tools? Check out these related actors:

| Actor | Description | Link |
| --- | --- | --- |
| Greatschools Scraper | Collect school ratings and data | [https://apify.com/parseforge/greatschools-scraper](https://apify.com/parseforge/greatschools-scraper) |
| Hubspot Marketplace Scraper | Extracts business app data from HubSpot marketplace | [https://apify.com/parseforge/hubspot-marketplace-scraper](https://apify.com/parseforge/hubspot-marketplace-scraper) |
| Franchise Direct Scraper | Franchise opportunity listings | [https://apify.com/parseforge/franchisedirect-scraper](https://apify.com/parseforge/franchisedirect-scraper) |
| PR Newswire Scraper | Collect press releases and news | [https://apify.com/parseforge/pr-newswire-scraper](https://apify.com/parseforge/pr-newswire-scraper) |
| Smart Apify Actor Scraper | Discover and analyze data collection tools with 70+ fields | [https://apify.com/parseforge/smart-apify-actor-scraper](https://apify.com/parseforge/smart-apify-actor-scraper) |

**Pro Tip:** 💡 Browse our complete collection of [data collection actors](https://apify.com/parseforge) to find the perfect tool for your business needs.

---

## 🆘 Need Help?

- Check the FAQ section above for common questions
- Visit the [Apify documentation](https://docs.apify.com) for platform guides
- Contact us at [Tally contact form](https://tally.so/r/BzdKgA)

---

> **⚠️ Disclaimer:** This Actor is an independent tool and is not affiliated with, endorsed by, or sponsored by Booksy or any of its subsidiaries. All trademarks mentioned are the property of their respective owners.