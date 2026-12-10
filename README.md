**[Companies House Search](https://apify.com/dz_omar/uk-companies-house-advanced-search?fpr=smcx63)** builds **lists of UK companies** with the **Companies House advanced company search**, the same filters as the register's own form: **nature of business (SIC code), registered office address, incorporation date, dissolved date, company status, company type and subtype, and words the company name must or must not contain**. Each company comes back as clean, structured data: **name, company number, status, type, incorporation and dissolution dates, SIC codes and registered office**. Turn on the details and every company also gets its **full registered office, accounts and confirmation statement due dates, officers, persons with significant control (PSCs) and filing history**.

It is built for **lead generation** (every new IT consultancy incorporated in Leeds this month, every new restaurant in Manchester this week), **sales and market research**, **accountants and company formation agents** looking for new businesses, **KYB and compliance teams**, and **data teams** who need UK company lists in bulk instead of the register's 5,000-row download.

## What does Companies House Search do?

- 🔎 **The register's advanced search, in bulk**: several SIC codes and several locations in one run, each with the same status, type, date and name filters
- 🆕 **New incorporations**: "incorporated in the last 30 days" works as a plain phrase, so a daily or weekly schedule gives you the newest companies every time
- 🧩 **Past the 5,000-result download limit**: a search that matches more is split by incorporation date automatically until every company is listed
- 📑 **Optional company details**: full registered office, accounts and confirmation statement due dates (and whether they are overdue), officers, PSCs with their nature of control, previous names and the latest filings with their PDF links
- ✅ **Complete rows**: every row says whether its details were included; a company found by two searches is delivered once

Running it on Apify also gives you **API access**, **scheduling**, **integrations** with Make, Zapier, n8n, Google Sheets and webhooks, and exports to **JSON, CSV and Excel**.

### What data can you extract from Companies House?

| Group | Fields |
|---|---|
| 🆔 Company | company name, company number, status, type, subtype, link to the company page |
| 📅 Dates | incorporation date, registered date, dissolution date, removed date |
| 🏭 Business | nature of business (SIC codes), with their descriptions in the details |
| 📍 Registered office | registered office address (full address in the details) |
| 📊 Accounts and confirmation statement (details) | next accounts made up to and due by, last accounts, next statement date and due by, last statement, overdue flags |
| 👥 Officers (details) | name, role, status, appointed and resigned dates, correspondence address, nationality, country of residence, occupation, date of birth (month and year, as published), officer page link |
| 🏛️ PSCs (details) | name, status, nature of control, notified date, address, legal form and registration number for companies, or the register's statement / exemption |
| 📜 Filing history (details) | date, form type, description, number of pages, PDF link (the 25 latest filings) |
| 🧭 Context | the search that found the company, details status, source, time of extraction |

### Why use Companies House Search on Apify?

The register's own search shows 20 companies a page, stops at 10,000 and downloads only the first 5,000. This Actor runs as many searches as you give it, goes past those limits, removes duplicates and can open every company page for you, so a list of new companies with their directors and accounts dates is one run instead of an afternoon of clicking.

## How to search UK companies by SIC code and location

1. Click **Try** to open the Actor in Apify Console (or add it to your account).
2. Enter one or more **SIC codes** (for example `62020` for IT consultancy, `56101` for licensed restaurants) and, if you like, one or more **registered office addresses** (a town, a district or a postcode such as `LS1 2RY`). Every SIC code is searched in every address.
3. Set **Incorporation date from / to** (a date, or words such as `30 days` or `1 week`), and tick the **Company status**, **Company type** and **Company subtype** you want. Use **Company names that contain** or **Exclude company names that contain** to narrow by name; **Dissolved date from / to** finds dissolved companies.
4. Turn on **Add company details** if you want officers, PSCs, accounts dates and filings for every company.
5. Set **Maximum companies** (start small; 0 means no limit) and click **Start**.
6. Download the results from the **Output** tab as JSON, CSV or Excel, or fetch them over the API.

> 💡 Leave a filter empty to ignore it; at least one filter is needed. Names match whole words in any order, like on the register (`green energy` also finds "ENERGY GREEN LTD"). SIC codes are 4 or 5 digits, one code per line.

## How much does it cost to search Companies House?

This Actor uses **pay-per-event** pricing: you pay for companies delivered, not for compute time.

| Event | FREE | BRONZE | SILVER | GOLD |
|---|---|---|---|---|
| Run start (per GB of memory; the default counts as one) | $0.003 | $0.0025 | $0.002 | $0.002 |
| Company found (name, number, status, type, dates, SIC codes, registered office) | $0.001 | $0.0009 | $0.0008 | $0.0007 |
| Company details add-on (accounts, officers, PSCs, filings; per company) | $0.002 | $0.0018 | $0.0016 | $0.0014 |

**Example costs on the FREE plan:**

- 1,000 new companies, list only: $0.003 + 1,000 × $0.001 = **$1.003**
- 100 new companies with details: $0.003 + 100 × $0.003 = **$0.303**
- 10,000 companies, list only: about **$10.00**

The details add-on is charged only when the details were read: a company whose pages could not be read in the run is still delivered and is not charged for them. Set **Max cost per run** in the run options and the Actor stops cleanly at that budget.

## Input and output examples

### Input

```json
{
    "sicCodes": ["62020", "62012"],
    "registeredOfficeAddresses": ["Leeds", "Manchester"],
    "incorporationFrom": "30 days",
    "companyStatus": ["active"],
    "companyType": ["ltd"],
    "includeDetails": true,
    "maxResults": 200
}
```

| Input | What it does |
|---|---|
| `"sicCodes": ["56101"]`, `"incorporationFrom": "7 days"` | Every licensed restaurant incorporated in the last 7 days, anywhere in the UK |
| `"registeredOfficeAddresses": ["EC1V"]`, `"companyStatus": ["active"]` | Active companies with their registered office in that postcode district |
| `"companyNameIncludes": "solar"`, `"companyNameExcludes": "holdings"` | Companies with "solar" in the name, without "holdings" |
| `"companyStatus": ["liquidation", "administration"]`, `"sicCodes": ["41201"]` | Construction companies in liquidation or administration |
| `"dissolvedFrom": "30 days"` | Companies dissolved in the last 30 days |
| `"companySubtype": ["community-interest-company"]` | Community interest companies |

### Output

One record per company (real output, shortened: one officer and two filings shown, the officer's name replaced):

```json
{
    "type": "company",
    "company_name": "TESCO CORPORATE TREASURY SERVICES PLC",
    "company_number": "08629715",
    "company_status": "active",
    "company_type": "plc",
    "company_subtype": null,
    "dissolution_date": null,
    "incorporation_date": "2013-07-30",
    "removed_date": null,
    "registered_date": "2013-07-30",
    "nature_of_business": ["70221"],
    "registered_office_address": "Tesco House, Shire Park Welwyn Garden City United Kingdom AL7 1GA",
    "company_profile": {
        "company_name": "TESCO CORPORATE TREASURY SERVICES PLC",
        "registered_office_address": "Tesco House, Shire Park, Kestrel Way, Welwyn Garden City, United Kingdom, AL7 1GA",
        "company_status": "Active",
        "company_type": "Public limited Company",
        "date_label": "Incorporated on",
        "date": "30 July 2013",
        "accounts": { "next_made_up_to": "26 February 2027", "next_due_by": "26 August 2027", "last_made_up_to": "28 February 2026", "overdue": false },
        "confirmation_statement": { "next_statement_date": "8 June 2027", "next_due_by": "22 June 2027", "last_statement_dated": "8 June 2026", "overdue": false },
        "sic_codes": [{ "code": "70221", "description": "Financial management" }],
        "previous_names": []
    },
    "officers": {
        "summary": "14 officers / 9 resignations",
        "items": [
            { "name": "SMITH, Jane", "status": "Active", "role": "Secretary", "appointed_on": "3 October 2025", "correspondence_address": "Tesco House, Shire Park, Kestrel Way, Welwyn Garden City, United Kingdom, AL7 1GA" }
        ],
        "complete": true
    },
    "persons_with_significant_control": {
        "summary": "1 active person with significant control / 0 active statements",
        "items": [
            {
                "name": "Tesco Plc",
                "status": "Active",
                "notified_on": "6 April 2016",
                "legal_form": "Public Limited Company",
                "registration_number": "00445790",
                "nature_of_control": ["Ownership of shares – 75% or more", "Ownership of voting rights - 75% or more", "Right to appoint or remove directors"]
            }
        ],
        "statements": [],
        "notice": null,
        "complete": true
    },
    "filing_history": [
        { "date": "16 Aug 2026", "type": "AA", "description": "Full accounts made up to 28 February 2026", "pages": 48, "document_url": "https://find-and-update.company-information.service.gov.uk/company/08629715/filing-history/MzUzODk4NzE4MGFkaXF6a2N4/document?format=pdf&download=0" },
        { "date": "21 Jun 2026", "type": "CS01", "description": "Confirmation statement made on 8 June 2026 with no updates", "pages": 3, "document_url": "https://find-and-update.company-information.service.gov.uk/company/08629715/filing-history/MzUyNzQ3ODUxN2FkaXF6a2N4/document?format=pdf&download=0" }
    ],
    "_meta": {
        "detailStatus": "ok",
        "companyUrl": "https://find-and-update.company-information.service.gov.uk/company/08629715",
        "search": { "companyNameIncludes": "TESCO PLC", "companyStatus": ["Active"], "companyType": ["Public limited company"] },
        "sourceUrl": "https://find-and-update.company-information.service.gov.uk/advanced-search",
        "scrapedAt": "2026-12-10T18:09:13.557Z"
    }
}
```

Field names follow the register's own download. Every row carries every field (null when not read), so CSV and Excel columns line up; the **Companies** and **Accounts, officers and PSCs** tabs of the Output show the flat columns most people need. `_meta.detailStatus` is `ok` (details included), `not_requested` (details off), `not_found` (the company page no longer exists), `unavailable` (the pages could not be read in this run; the company is still delivered and the add-on is not charged) or `not_charged` (your budget ran out before the add-on).

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[California Business & UCC Lien Search](https://apify.com/dz_omar/california-bizfile-scraper?fpr=smcx63)** | California business entities & UCC liens: status, registered agent and filings |
| **[realestate.com.au Agents Scraper](https://apify.com/dz_omar/realestate-com-au-agents-scraper?fpr=smcx63)** | Agents & agencies by suburb or postcode: emails, phones, listing counts & median sold price |
| **[AI Scraper](https://apify.com/dz_omar/ai-lead-extractor?fpr=smcx63)** | Emails, phones, job titles & social links from any website, plus custom AI data fields |
| **[LinkedIn Jobs Scraper](https://apify.com/dz_omar/linkedin-jobs-scraper?fpr=smcx63)** | LinkedIn job postings with salary ranges, applicant counts & the recruiter who posted |
| **[Product Hunt Scraper](https://apify.com/dz_omar/product-hunt-pro?fpr=smcx63)** | Product Hunt leaderboards, makers, reviews & comments by keyword, topic or URL |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### Is it legal to scrape Companies House?

Companies House publishes the register for anyone to search without registering, and the Actor reads only what any visitor sees, without logging in. Officer and PSC records contain personal data: you are responsible for how you use it, including UK GDPR, PECR and anti-spam rules. This is not legal advice.

### Do I need a Companies House account or API key?

No. You only need your Apify account. There are no cookies, API keys or accounts to set up.

### How do I get new companies incorporated this week?

Set **Incorporation date from** to `7 days` (or `1 week`), add your SIC codes and locations, tick **Active**, and schedule the run weekly in Apify Console. Each run lists the companies incorporated in that window.

### How does it go past the 5,000-result limit?

The register downloads only the first 5,000 companies of a search. When a search matches more, the Actor divides it by incorporation date into parts under the limit and lists every part. The only companies it cannot reach that way are the roughly 27,000 old records the register holds without an incorporation date; when a search would include them, a notice row (never charged) says how many.

### Which SIC codes can I use?

Any code the register accepts: the current 5-digit SIC 2007 codes (for example `62020`, `56101`, `68100`) and the older 4-digit codes. The register takes one code per search, so enter one code per line; each one is searched separately and duplicates are removed.

### How does the registered office address filter work?

Like the register's own box: it matches whole words of the address, so `Leeds`, `West Yorkshire`, `LS1` or a full postcode such as `LS1 2RY` (with its space) all work. Enter several to search several places in one run.

### How fresh is the data?

Every search and every company page is read live from Companies House when the run starts, so new incorporations appear as soon as the register shows them.

### Why are some officers or filings missing from the details?

The details carry the first 105 officers, the first 70 PSCs and the 25 latest filings of each company, which covers almost every company in full; `complete: false` on the officers or PSCs tells you when a company has more.

### Can I use it through the API or on a schedule?

Yes. Start runs from the Apify API, any Apify client, Make, Zapier or n8n, or schedule them in Apify Console.

### What happens if a run stops part-way?

Every company is saved as soon as it is read and the run status message says what happened. Companies already delivered are not delivered or charged again in the same run.

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only**: data visible to any visitor of the public register, no login, no cookies.
- **Rate limiting**: modest request rates with back-off.
- **Data protection**: no storage of personal information or unauthorized data collection.
- **Commercial use**: suitable for business intelligence and research.
- No affiliation with or endorsement by Companies House is implied.

---

*Companies House Search by FlowExtract API. Turn any website into structured data.*
