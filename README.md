[Allrecipes Scraper   Low Cost](https://apify.com/delectable_incubator/allrecipes-scraper---low-cost?fpr=data)

![AllRecipes Search Scraper - PrimeScrape](https://images.apifyusercontent.com/KfUrgxNI6fhkZ1AgPNYmbhoBp9K7mpRl1G-RO5AsBMc/w:1800/cb:1/aHR0cHM6Ly9pLmliYi5jby9qa05TNzN3WC9yZWFkbWUucG5n.webp)

---

## AllRecipes Search Scraper 🔍📄👩‍🍳🍽️

The AllRecipes Search Scraper is a fast, reliable, and scalable automation tool designed to extract structured recipe data directly from AllRecipes search results.

It transforms raw recipe listings into clean, structured datasets ready for food analytics, content creation, trend discovery, and data-driven applications.

---

## AllRecipes Search Scraper 🥗📊🍳

This scraper automatically extracts structured recipe data from AllRecipes based on keyword search.

Ideal for food bloggers, developers, analysts, and data professionals.

---

## 🎯 What This Scraper Does

Simply provide a keyword and the number of recipes to extract, and the scraper will automatically collect structured recipe data.

✅ Extracts recipe listings from AllRecipes

✅ Supports keyword-based search

✅ Handles pagination automatically

✅ Respects maxitems limits

✅ Cleans and structures recipe data

✅ Captures ratings, categories, and metadata

✅ Ready for analytics and integrations

---

## 📊 Data Extracted

🍽️ Recipe Fields

| Field | Description |
| --- | --- |
| 🆔 `id` | Unique recipe identifier |
| 🏷 `title` | Recipe title |
| 🔗 `url` | Direct recipe page URL |
| 🖼 `image_url` | Recipe image thumbnail |
| ⭐ `rating` | Average user rating (out of 5) |
| 💬 `rating_count` | Number of ratings submitted |
| 🥗 `category` | Recipe category (e.g. dessert, pizza, vegan) |

---

## 🛠 How to Use

1️⃣ Configure Input

Provide a bulk keyword and max number of results:

```
{
  "keyword": ["pizza"],
  "maxitems": 100
}
```

2️⃣ Run the Actor

The scraper will:

• Perform keyword-based search

• Automatically paginate results

• Extract recipe listings

• Collect ratings and metadata

• Structure and clean the dataset

3️⃣ Export the Dataset

Download your results in multiple formats:

✅ JSON

✅ CSV

✅ Excel

✅ XML

✅ HTML

---

## ⚙️ Input Configuration

### 📥 Input Example

```
{
  "keyword": ["cake"],
  "maxitems": 100
}
```

### Input Fields

| Field | Type | Description |
| --- | --- | --- |
| `keyword` | array | Bulk Search keyword for recipes |
| `maxitems` | integer | Maximum number of recipes to extract (≤100) |

---

## 📤 Output Example

```
{
  "id": "6648543",
  "title": "Easy Homemade Pizza Dough",
  "url": "https://www.allrecipes.com/recipe/20171/quick-and-easy-pizza-crust/",
  "image_url": "https://www.allrecipes.com/example.jpg",
  "rating": 4,
  "rating_count": "4118",
  "category": "Pizza Dough and Crust Recipes"
}
```

---

## 📊 Output explanation

| Field | Description |
| --- | --- |
| `id` | Recipe ID |
| `title` | Recipe title |
| `url` | Recipe link |
| `image_url` | Recipe image |
| `rating` | Rating score |
| `rating_count` | Number of reviews |
| `category` | Recipe category |

---

## 🌍 Why Use This Scraper?

🥗 Dataset Creation — Build structured recipe datasets

📈 Trend Analysis — Discover popular recipes and cuisines

🔄 Automation — Schedule recurring data extraction

🧠 Content Creation — Feed blogs, apps, or platforms

🤖 AI & Data — Train models on food and recipe data

⚡ Scalable — Designed for high-volume scraping

---

## ⚠️ Disclaimer

This tool is an independent solution and is not affiliated with or endorsed by AllRecipes.

---

## 💸 Pricing

This scraper runs on a **pay per events subscription model**.

You only pay for **successful runs**.

💳 **Price:** $2.89 / 1000 results

---

## Related Actors

If you're interested in other Cooking scrapers, explore more scrapers

(Coming soon)

---

## 📬 Support

⭐⭐⭐⭐⭐ Leave a 5-star rating if you like this tool

---

## 🌍 PrimeScrape

Built for scalable web data extraction & automation

Contact for custom scraping solutions or enterprise requests via Apify or by email.