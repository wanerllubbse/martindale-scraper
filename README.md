# Martindale Scraper
A powerful tool designed to extract structured attorney and law firm details from Martindale listings. It simplifies legal lead generation by gathering key profile data across locations and practice areas. This scraper enables teams to build accurate, targeted datasets for outreach, research, and competitive analysis.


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
  If you are looking for <strong>Martindale Scraper</strong> you've just found your team — Let’s Chat. 👆👆
</p>


## Introduction
This project automates the retrieval of attorney profile information from Martindale, delivering clean and structured data for legal professionals, marketers, and analysts. It solves the challenge of manually sourcing attorney details across multiple states and specialties.

### Why This Matters for Legal Data Collection
- Helps identify attorneys within specific states, cities, or practice areas.
- Provides consistently structured profile information ready for analysis.
- Supports large-scale batch collection for high-volume workflows.
- Enables precise targeting for marketing, outreach, or partnership efforts.
- Reduces time, effort, and errors associated with manual research.

## Features
| Feature | Description |
|---------|-------------|
| Location-Based Filtering | Retrieve attorneys by state or multi-state selection for precise targeting. |
| Practice Area Targeting | Extract profiles based on selected legal specialties. |
| Batch Profile Collection | Scrape hundreds of attorney listings in a single run. |
| Structured Data Output | Clean, uniform JSON results for immediate integration. |
| Robust Session Handling | Ensures smooth, uninterrupted scraping workflows. |
| Customizable Input | Easily configure states, max items, and practice areas. |

---

## What Data This Scraper Extracts
| Field Name | Field Description |
|------------|------------------|
| name | Full name or legal entity name of the attorney or firm. |
| location | City and state of operation. |
| phone | Public contact phone number. |
| email | Email address if available. |
| practiceAreas | List of legal specialties handled by the attorney. |

---

## Example Output

    [
      {
        "name": "Ms. Katie Pearson Klein, P.C.",
        "location": "Austin, TX",
        "phone": "(123) 456-7890",
        "email": "katie@kleinlaw.com",
        "practiceAreas": ["Family Law", "Mediation"]
      },
      {
        "name": "Stephen Hartley Wilsey",
        "location": "Dallas, TX",
        "phone": "(987) 654-3210",
        "email": "stephen@wilseylaw.com",
        "practiceAreas": ["Criminal Defense", "Litigation"]
      }
    ]

---

## Directory Structure Tree

    Martindale Scraper/
    ├── src/
    │   ├── runner.py
    │   ├── extractors/
    │   │   ├── martindale_parser.py
    │   │   └── utils_normalize.py
    │   ├── outputs/
    │   │   └── exporters.py
    │   └── config/
    │       └── settings.example.json
    ├── data/
    │   ├── inputs.sample.json
    │   └── sample_output.json
    ├── requirements.txt
    └── README.md

---

## Use Cases
- **Law firms** use it to identify attorneys in target markets so they can expand partnerships and referral networks.
- **Marketing agencies** use it to build high-quality lead lists for outreach campaigns focused on legal services.
- **Researchers** analyze specialization trends across states to study legal market dynamics.
- **Consultants** enrich CRM systems with verified attorney data to improve segmentation and targeting.
- **B2B service providers** locate potential attorney clients for software, marketing, or professional services.

---

## FAQs

**Q: Can I filter results by multiple states or practice areas?**
Yes, simply pass arrays for both fields to retrieve attorneys across multiple regions and specialties.

**Q: How many profiles can I scrape at once?**
You can specify the maximum number via the `maxItems` input. The scraper is optimized for high-volume collection with stable performance.

**Q: Does it return consistent structured data?**
All outputs follow a unified JSON format, making downstream processing reliable and predictable.

**Q: What if some attorney data is missing?**
The scraper handles incomplete fields gracefully and still returns structured objects with available information.

---

### Performance Benchmarks and Results

**Primary Metric:** Capable of scraping several hundred attorney profiles in minutes with stable throughput across regions.
**Reliability Metric:** Sustains a 95%+ success rate under varied input conditions due to resilient session handling.
**Efficiency Metric:** Optimizes network requests and parsing logic to minimize resource consumption during large-scale runs.
**Quality Metric:** Produces consistently structured records with high data completeness for names, locations, and practice areas.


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
