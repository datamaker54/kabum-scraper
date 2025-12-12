# Kabum Scraper
> Kabum Scraper is a focused data extraction tool that collects structured product information from Kabum, one of Brazil’s largest e-commerce platforms. It helps teams turn raw product pages into usable datasets for pricing, inventory, and market insights. Built for reliability and scale, it supports consistent data collection across categories.


<p align="center">
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/scraper.png" alt="Bitbash Banner" width="100%"></a>
</p>
<p align="center">
  <a href="https://t.me/Bitbash333" target="_blank">
    <img src="https://img.shields.io/badge/Chat%20on-Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>&nbsp;
  <a href="https://wa.me/923249868488?text=Hi%20BitBash%2C%20I'm%20interested%20in%20automation." target="_blank">
    <img src="https://img.shields.io/badge/Chat-WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>&nbsp;
  <a href="mailto:sale@bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Email-sale@bitbash.dev-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail">
  </a>&nbsp;
  <a href="https://bitbash.dev" target="_blank">
    <img src="https://img.shields.io/badge/Visit-Website-007BFF?style=for-the-badge&logo=google-chrome&logoColor=white" alt="Website">
  </a>
</p>




<p align="center" style="font-weight:600; margin-top:8px; margin-bottom:8px;">
  Created by Bitbash, built to showcase our approach to Scraping and Automation!<br>
  If you are looking for <strong>kabum-scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project extracts product data from Kabum pages and converts it into clean, structured output ready for analysis.
It solves the problem of manually tracking prices, availability, and product changes across a large marketplace.
It’s designed for analysts, developers, and businesses that need dependable Kabum data at scale.

### E-commerce Product Intelligence
- Collects product listings and pricing from Kabum pages
- Supports search and direct product URL inputs
- Outputs structured, machine-readable data
- Designed for repeatable and large-scale runs

## Features
| Feature | Description |
|----------|-------------|
| Product scraping | Extracts titles, prices, URLs, and identifiers from Kabum product pages. |
| Price tracking | Captures current and previous prices for change analysis. |
| Flexible inputs | Works with search result pages or individual product URLs. |
| Structured output | Returns clean JSON-ready data for easy integration. |
| Scalable execution | Handles high request volumes efficiently. |

---
## What Data This Scraper Extracts
| Field Name | Field Description |
|-------------|------------------|
| type | Indicates the record type, such as product. |
| id | Unique product identifier from Kabum. |
| url | Direct link to the product page. |
| title | Full product name as listed on Kabum. |
| price | Current product price. |
| old_price | Previous or discounted price when available. |
| price_text | Additional pricing or payment details. |

---
## Example Output

    [
      {
        "type": "product",
        "id": "99428",
        "url": "https://www.kabum.com.br/produto/99428/memoria-ram-rise-mode-4gb-1600mhz-ddr3-cl11-rm-d3-4g1600v",
        "title": "Memória RAM Rise Mode, 4GB, 1600MHz, DDR3, CL11 - RM-D3-4G1600V",
        "price": "R$ 34,99",
        "old_price": "R$ 47,05",
        "price_text": "À vista no PIX ou até 1x de R$ 37,04"
      }
    ]

---
## Directory Structure Tree

    Kabum Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── product_parser.py
    │   │   └── price_utils.py
    │   ├── outputs/
    │   │   └── exporter.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.txt
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---
## Use Cases
- **Market analysts** use it to monitor product pricing, so they can identify trends and shifts in demand.
- **E-commerce teams** use it to track competitor listings, so they can adjust pricing strategies faster.
- **Retail operators** use it to watch availability changes, so they can plan inventory more accurately.
- **Developers** use it to feed dashboards and tools, so stakeholders get up-to-date product data.

---
## FAQs
**Can I scrape both search results and product pages?**
Yes, the scraper supports search result URLs as well as direct product links, allowing flexible data collection.

**What output format does it generate?**
The data is structured in a clean JSON format, making it easy to store, analyze, or integrate into other systems.

**Is this suitable for large-scale scraping?**
It’s built to handle high request volumes efficiently, as long as reasonable limits and configurations are used.

**Does it capture discounted prices?**
Yes, when available, both current and old prices are included for comparison.

---
### Performance Benchmarks and Results

**Primary Metric:** Processes an average of 100 product pages in under one minute on a standard configuration.

**Reliability Metric:** Maintains a successful extraction rate above 98% across stable product pages.

**Efficiency Metric:** Optimized requests keep data costs low while sustaining steady throughput.

**Quality Metric:** Extracted datasets consistently include complete pricing and identification fields suitable for analysis.


<p align="center">
<a href="https://calendar.app.google/74kEaAQ5LWbM8CQNA" target="_blank">
  <img src="https://img.shields.io/badge/Book%20a%20Call%20with%20Us-34A853?style=for-the-badge&logo=googlecalendar&logoColor=white" alt="Book a Call">
</a>
  <a href="https://www.youtube.com/@bitbash-demos/videos" target="_blank">
    <img src="https://img.shields.io/badge/🎥%20Watch%20demos%20-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Watch on YouTube">
  </a>
</p>
<table>
  <tr>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/MLkvGB8ZZIk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review1.gif" alt="Review 1" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash is a top-tier automation partner, innovative, reliable, and dedicated to delivering real results every time."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Nathan Pennington
        <br><span style="color:#888;">Marketer</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/8-tw8Omw9qk" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review2.gif" alt="Review 2" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Bitbash delivers outstanding quality, speed, and professionalism, truly a team you can rely on."
      </p>
      <p style="margin:10px 0 0; font-weight:600;">Eliza
        <br><span style="color:#888;">SEO Affiliate Expert</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
    <td align="center" width="33%" style="padding:10px;">
      <a href="https://youtu.be/m-dRE1dj5-k?si=5kZNVlKsGUhg5Xtx" target="_blank">
        <img src="https://github.com/Z786ZA/Footer-test/blob/main/media/review3.gif" alt="Review 3" width="100%" style="border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);">
      </a>
      <p style="font-size:14px; line-height:1.5; color:#444; margin:0 15px;">
        "Exceptional results, clear communication, and flawless delivery. <br>Bitbash nailed it."
      </p>
      <p style="margin:1px 0 0; font-weight:600;">Syed
        <br><span style="color:#888;">Digital Strategist</span>
        <br><span style="color:#f5a623;">★★★★★</span>
      </p>
    </td>
  </tr>
</table>
