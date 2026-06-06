[Arbeitsagentur Scraper](https://apify.com/signalflow/arbeitsagentur-scraper?fpr=data)

# 🇩🇪 Bundesagentur für Arbeit ($2.00/1k) - Jobs, Emails, Phones & Radius

⚡ **Fast & Async:** Built with high-performance async technology for maximum speed.
📞 **Contact Details:** Extracts **Emails** and **Phone Numbers** from job descriptions.
📍 **Radius Search:** The ONLY actor that supports precise radius filtering (Umkreis).

---

## ✨ Features

- **Deep Data Extraction**: Scrapes full job descriptions, employer addresses, and contact info.
- **Smart Contact Scraping**: Uses advanced regex and HTML parsing to find emails and phone numbers hidden in text.
- **Advanced Filters**:

- **Radius (Umkreis)**: Filter jobs within X km of a city.
- **Sort**: Sort by **Relevance** or **Publication Date**.
- **Internal & External Jobs**: Automatically handles both direct Arbeitsagentur listings and external partner links.
- **No Subscription Required**: Pay only for what you scrape.

## 📥 Input Parameters

| Parameter | Type | Default | Description |
| --- | --- | --- | --- |
| `search_term` | String | `Reinigungskraft` | Job title or keyword (e.g., "Softwareentwickler", "Elektriker"). |
| `location` | String | `Berlin` | City or region for the search. |
| `radius` | Integer | `25` | Search radius in kilometers (e.g., 10, 25, 50, 100). |
| `sort_by` | String | `relevanz` | Sort results by `relevanz` (Relevance) or `datum` (Date). |
| `max_items` | Integer | `100` | Maximum number of job listings to scrape. |

## 📄 Output Example

```
{
  "allianzpartnerName": "KEINE_ANGABE",
  "allianzpartnerUrl": "KEINE_ANGABE",
  "url": "https://www.arbeitsagentur.de/jobsuche/jobdetail/14831-HRMSUAV9ITEEDFDD-S",
  "cipherNumber": "KEINE_ANGABE",
  "employerName": "Aktuell Personal-Service GmbH",
  "contractDuration": "UNBEFRISTET",
  "descriptionText": "Wir suchen zum nächst möglichen Zeitpunkt... Kontakt: bewerbung@aktuell-personal.de...",
  "entryPeriod": "2025-12-01",
  "externalURL": "KEINE_ANGABE",
  "isExternal": false,
  "isFullTime": true,
  "isWorkFromHome": false,
  "jobType": "ARBEIT",
  "location": "10409 Berlin, Berlin, Deutschland",
  "mainJob": "Reinigungskraft",
  "referenceNumber": "14831-HRMSUAV9ITEEDFDD-S",
  "salaryNote": "ab 14,53 €",
  "startDate": "2025-12-01",
  "title": "Reinigungskraft (m/w/d)",
  "applicationEmail": "bewerbung@aktuell-personal.de",
  "applicationPhone": "0175 349 3788",
  "firstPublicationDate": "2025-11-18",
  "lastUpdatedAt": "2025-11-18T10:01:20.528",
  "employerAddress": "Greifswalder Str. 154, 10409 Berlin"
}
```

---

# 🇩🇪 Deutsche Beschreibung

**Der günstigste und leistungsstärkste Actor für die Jobbörse der Bundesagentur für Arbeit.**

🚀 **Bester Preis:** Nur **$2.00 pro 1.000 Ergebnisse**.
📞 **Kontaktdaten:** Extrahiert **E-Mails** und **Telefonnummern** aus den Stellenbeschreibungen.
📍 **Umkreissuche:** Unterstützt präzise Radius-Filterung.

## Funktionen

- **Vollständige Details:** Lädt Stellenbeschreibungen, Adressen und Ansprechpartner.
- **Intelligente Suche:** Filterung nach Ort, Umkreis (km) und Sortierung (Datum/Relevanz).
- **Intern & Extern:** Verarbeitet sowohl interne Angebote der Arbeitsagentur als auch externe Links.

## Nutzung

Geben Sie einfach Suchbegriff (z.B. "Maler"), Ort (z.B. "München") und den gewünschten Umkreis an. Der Actor liefert Ihnen strukturierte Daten im JSON, CSV oder Excel Format.