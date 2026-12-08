<div align="center">

# scrapebot

### A lightweight web scraper that turns a car-listings page into clean, structured links.

  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/BeautifulSoup-4B8BBE?style=for-the-badge&logo=python&logoColor=white" alt="BeautifulSoup"/>
  <img src="https://img.shields.io/badge/Requests-2B2B2B?style=for-the-badge&logo=python&logoColor=white" alt="Requests"/>

</div>

<br/>

scrapebot fetches an automotive classifieds page, parses the HTML and extracts every listing link from the results grid. It's the foundation of the lead-generation and data-collection tooling I later built for Akiral.

## ✨ Highlights

- **Fetch → parse → extract** pipeline split into small, testable functions.
- **Targeted DOM selection** with BeautifulSoup to pull only the listing cards.
- **Defensive error handling** at every step, so a failed request or a layout change doesn't crash the run.

## Run it

```bash
pip install requests beautifulsoup4
python scrape.py
```

The script prints the list of listing URLs found on the target page. Change `URL` at the top of `scrape.py` to point it at another page with the same layout.

## How it works

| Step | Function | What it does |
|---|---|---|
| 1 | `search_cars(url)` | Requests the page and returns its HTML |
| 2 | `parsing(html)` | Builds a BeautifulSoup tree |
| 3 | `find_link(soup)` | Finds the cards container and collects every `href` |

<sub>Built by <a href="https://github.com/devHoff">Arthur Hoffmann</a>.</sub>
