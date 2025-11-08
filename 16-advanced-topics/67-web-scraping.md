# Web Scraping
> Data extraction from websites

## সূচিপত্র
- [Cheerio](#cheerio)
- [Puppeteer](#puppeteer)
- [Best Practices](#best-practices)

---

## Cheerio

```bash
npm install cheerio axios
```

```javascript
import axios from 'axios';
import * as cheerio from 'cheerio';

const { data } = await axios.get('https://example.com');
const $ = cheerio.load(data);

// Select elements
const title = $('h1').text();
const links = $('a').map((i, el) => $(el).attr('href')).get();

// Extract data
$('.product').each((i, el) => {
  const name = $(el).find('.name').text();
  const price = $(el).find('.price').text();
  console.log({ name, price });
});
```

---

## Puppeteer

```bash
npm install puppeteer
```

```javascript
import puppeteer from 'puppeteer';

const browser = await puppeteer.launch();
const page = await browser.newPage();

await page.goto('https://example.com');

// Wait for selector
await page.waitForSelector('.products');

// Extract data
const products = await page.evaluate(() => {
  return Array.from(document.querySelectorAll('.product')).map(el => ({
    name: el.querySelector('.name').textContent,
    price: el.querySelector('.price').textContent
  }));
});

// Take screenshot
await page.screenshot({ path: 'screenshot.png' });

await browser.close();
```

---

## Best Practices

✅ Respect robots.txt
✅ Add delays between requests
✅ Use user agent
✅ Handle errors gracefully
✅ Cache responses

---

**পরবর্তী**: [Pub/Sub Patterns](./68-pubsub-patterns.md)
