[Domaincomau Scraper](https://apify.com/scrapemind/Domaincomau-Scraper?fpr=data)

Extract structured real estate data from Domain.com.au at scale.

This actor allows you to scrape property listings, including detailed information such as prices, descriptions, images, and features from Domain.com.au.

---

## 🚀 Features

- Scrape property listings (buy, rent, sold)
- Extract detailed property data:

- Address
- Price
- Bedrooms / Bathrooms
- Property type
- Images
- Description
- Supports search URLs and listing pages
- Fast and scalable scraping
- Export data as JSON, CSV, or Excel

---

## 📥 Input

Provide a Domain.com.au search or listing URL.

### Example

```
{
  "startUrls": [
    "https://www.domain.com.au/rent/sydney-nsw-2000/"
  ],
  "maxPages": 5
}
```

### Options

- `startUrls` (required): One or more Domain search/listing URLs
- `maxPages` (optional): Number of pages to scrape

---

## 📤 Output

Each item contains structured property data:

```
{
  "address": "123 Example St, Sydney NSW",
  "price": "$750/week",
  "beds": 2,
  "baths": 1,
  "type": "Apartment",
  "images": [],
  "description": "..."
}
```

---

## ⚡ Use Cases

- Real estate market analysis
- Lead generation
- Investment research
- Building property datasets
- Monitoring listings and price changes

---

## 💡 Tips

- For large datasets, increase `maxPages`
- Batch your requests into fewer runs to reduce cost
- Use multiple URLs to cover different suburbs or filters

---

## 🔌 API Usage

```
curl "https://api.apify.com/v2/acts/scrapemind~domaincomau-scraper/runs?token=YOUR_API_TOKEN" \
  -X POST \
  -d @input.json \
  -H "Content-Type: application/json"
```

---

## 📊 Why use this actor?

Domain.com.au is one of the largest real estate platforms in Australia, and extracting data manually is time-consuming. This actor automates the process and delivers clean, structured data ready for analysis.

---

## 📩 Support

If you have any issues or feature requests, feel free to contact me.

---

## ⭐ If this actor helps you, consider leaving a review!