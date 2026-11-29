# Class Central Course Scraper

A Python scraper (2023) that opens [Class Central](https://www.classcentral.com/) in a headless Chrome browser, waits for the page to load and saves it as a local HTML copy. It then rewrites relative image paths so the copy displays correctly, and uses Google Translate to translate the course listings. The HTML files in this repo are the scraped output, one per category.

**Stack:** Python · Selenium · BeautifulSoup · googletrans

## How it works

1. Selenium opens the site in headless Chrome and waits for the navigation menu to appear.
2. BeautifulSoup parses the page source and writes it to an HTML file.
3. Relative `srcset` image paths are replaced with full URLs.
4. Text is translated with `googletrans`.

## Run

Requires Python 3 and Google Chrome.

```bash
pip install selenium beautifulsoup4 googletrans==4.0.0rc1
python Web-Scrape-Test.py
```

## Author

**Elpidio Marquez** · [Portfolio](https://elpidiomarquez.com/) · [LinkedIn](https://www.linkedin.com/in/elpidio-guillermo-marquez-166bb3241/) · [GitHub](https://github.com/ElpidioG)
