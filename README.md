# Google Lens Scraper

[<img width="950" height="300" alt="Google Lens Scraper" src="https://github.com/user-attachments/assets/fa2c4c46-d1f0-48c6-9972-89acd5bc519b" />](https://serpapi.com/google-lens-api?utm_source=github_google_lens_scraper)

Google Lens Scraper - A tool to scrape Google Lens visual search results with a simple API. Get visual matches, product information, exact matches, and AI-powered image analysis results.

We provide the results in a structured JSON format, eliminating the need for parsing, coding, proxies, or any other web scraping headaches for developers.

## How to scrape Google Lens?

Using a simple GET request, you can retrieve Google Lens search results:

```
https://serpapi.com/search.json?engine=google_lens&url=https://example.com/image.jpg&api_key=YOUR_API_KEY
```

- Register for free at [SerpApi to get your API Key](https://serpapi.com?utm_source=github_google_lens_scraper)
- `url` parameter: defines the URL of an image to perform the Google Lens search.
- `type` parameter (optional): specifies search category (`all`, `products`, `visual_matches`, `exact_matches`).

## Code examples
Here are some code examples based on your favorite programming languages.

### cURL Integration

``` bash
curl --get https://serpapi.com/search \
 -d engine="google_lens" \
 -d url="https://example.com/image.jpg" \
 -d api_key="secret_api_key"
```

### Python Integration

Step 1:
Create a new `main.py` file.

Step 2:
Install [requests package](https://pypi.org/project/requests/) with:
```
pip install requests
```

Step 3:
Add this code to your file:
``` py
import requests
SERPAPI_API_KEY = "YOUR_SERPAPI_API_KEY"

params = {
    "api_key": SERPAPI_API_KEY,
    "engine": "google_lens",
    "url": "https://example.com/image.jpg"
}

search = requests.get("https://serpapi.com/search", params=params)
response = search.json()
print(response)
```

If you're only interested in the `visual_matches`, you can print them from the response directly:

``` py
print(response["visual_matches"])
```

### JavaScript Integration

Step 1:
Install the [SerpApi JavaScript package](https://github.com/serpapi/serpapi-javascript):
```
npm install serpapi
```

Step 2:
Create a new `index.js` file.

Step 3:
Add this to your file:
``` js
const { getJson } = require("serpapi");
getJson({
  api_key: API_KEY,
  engine: "google_lens",
  url: "https://example.com/image.jpg"
}, (json) => {
  console.log(json["visual_matches"]);
});
```

### Other Programming Languages
While you can use our APIs using a simple GET request with any programming language, you can also see our ready-to-use libraries here: [SerpApi Integrations](https://serpapi.com/integrations?utm_source=github_google_lens_scraper).

## Google Lens Scraper Parameters
Please find the parameters for the Google Lens API below:

| Name           | Description                                                                                                                                      | Requirement |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------|-------------|
| url            | Parameter defines the URL of an image to perform the Google Lens search                                                                          | Required    |
| **Search Type**    |                                                                                                                                              |             |
| type           | Parameter defines the search type: `all` (default), `about_this_image`, `products`, `exact_matches`, `visual_matches`                            | Optional    |
| **Localization**   |                                                                                                                                              |             |
| hl             | Parameter defines the two-letter language code (e.g., `en`, `es`, `fr`)                                                                          | Optional    |
| country        | Parameter defines the two-letter country code for localized results                                                                              | Optional    |
| **Filters**        |                                                                                                                                              |             |
| q              | Parameter defines a search query to refine results                                                                                               | Optional    |
| safe           | Parameter defines content filtering: `active` or `off`                                                                                           | Optional    |
| **Advanced**       |                                                                                                                                              |             |
| no_cache       | Parameter to force fresh results                                                                                                                 | Optional    |

Visit [our documentation](https://serpapi.com/google-lens-api) for more information on all available parameters.


## Available data on Google Lens (JSON Response)
Google Lens can return different information from time to time. Here is what the `visual_matches` array may contain:

``` json
 "visual_matches": [
    {
      "position": "Integer - Position of the result",
      "title": "String - Title of the matching result",
      "link": "String - URL to the source page",
      "source": "String - Source website name",
      "thumbnail": "String - URL to the thumbnail image",
      "image": "String - URL to the full image",
      "rating": "Float - Product rating (if applicable)",
      "reviews": "Integer - Number of reviews (if applicable)",
      "price": {
        "value": "Float - Numeric price value",
        "currency": "String - Currency code",
        "extracted_value": "Float - Extracted numeric price"
      },
      "in_stock": "Boolean - Whether the product is in stock"
    }
  ],
```

The API response also includes:
- `related_content`: Related search queries and suggestions
- `ai_overview`: AI-generated summary (when available)

## Use cases
Here are some use cases for the Google Lens API:

- Build visual search applications to identify products from images.
- Create price comparison tools by searching for products using images.
- Build plant, animal, or object identification apps.
- Create reverse image search tools for content verification.
- Build shopping apps that let users search by taking photos.
- Identify artwork, landmarks, or text from images.

## Blog tutorial
- [Scraping Google Lens' (visual and exact matches)](https://serpapi.com/blog/scraping-google-lens-new-layout-visual-matches/)
- [Scrape Google Lens with Python](https://serpapi.com/blog/scrape-google-lens/)
- [How to Scrape Google Lens Results](https://serpapi.com/blog/how-to-scrape-google-lens-results/)

Interesting use cases:
- [Build "Plant Identifier" app with Google Lens API](https://serpapi.com/blog/build-plant-identifier-app-with-google-lens-api/)
- [Building an Image Search Engine app with Google Lens API](https://serpapi.com/blog/building-an-image-based-search-app-with-google-lens-api/)
- [Uploading Images and Searching with Google Lens via SerpApi](https://serpapi.com/blog/uploading-images-and-searching-with-google-lens-via-serpapi/)

## Video tutorial
- [Image search by scraping Google Lens (simple API)](https://www.youtube.com/watch?v=FfUHu9R3Lu0)

## Contacts
Feel free to reach out via `contact@serpapi.com`.

Check other [Google Scrapers](https://github.com/serpapi/google-scraper) from SerpApi.
