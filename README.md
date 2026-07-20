# How to Use ScraperAPI with Puppeteer: Complete Setup Guide — Proxy Mode, Common Pitfalls, JavaScript Rendering, and Plan Comparison (With Free Trial Details)

So you've got Puppeteer running locally, your headless Chrome is happily fetching pages — and then you point it at Amazon, LinkedIn, or any site with halfway-decent anti-bot protection, and suddenly you're staring at a CAPTCHA screen or a 403 wall.

This is the point where most people start Googling "how to use ScraperAPI with Puppeteer," land on three different Stack Overflow threads with conflicting answers, and feel slightly cheated by their own toolchain. So let's just sort it out properly.

---

**What This Guide Covers:**

This walkthrough covers everything you need to get Puppeteer and ScraperAPI working together the right way — not the "technically compiles but breaks after two pages" way. We'll go through:

- Why the naive approach (sending Puppeteer requests to ScraperAPI's HTTP endpoint) doesn't work
- The correct proxy-based integration method with full working code
- How to handle JavaScript-rendered pages using ScraperAPI's Rendering Instruction Set
- What ScraperAPI's credit system actually costs at your scale
- A full plan comparison across every tier

---

**Why Puppeteer Alone Runs Into Walls**

Puppeteer is genuinely great for scraping JavaScript-heavy sites. It spins up a real Chromium instance, executes JS, waits for dynamic content to load, and lets you interact with the page like a human would — clicks, form fills, scroll events, the whole thing.

The problem isn't Puppeteer itself. The problem is that websites know what headless browsers look like. A plain Puppeteer request, without any proxy rotation or fingerprint masking, carries all sorts of telltale signs: the User-Agent, missing browser plugins, unusual TLS fingerprints, request timing patterns. Bot detection systems at scale — Cloudflare, Datadome, PerimeterX, Amazon's own stack — pick these up almost immediately.

The conventional response is "just add a proxy." That's mostly right, but a single proxy (or even a small rotating pool you manage yourself) still leaves you exposed. One IP gets flagged, you swap it, that one gets flagged too. Managing this at any meaningful volume is a part-time job in itself.

ScraperAPI exists to take that job off your plate: it sits between your Puppeteer instance and the target site, handles proxy rotation from a pool of 40M+ IPs across 50+ countries, manages CAPTCHAs, applies automatic retries on failed requests, and bills you only for successful ones. Your Puppeteer code doesn't change much — you just tell it to route through ScraperAPI's proxy instead of going direct.

---

**The Wrong Way First (So You Don't Make This Mistake)**

A lot of developers' first instinct when integrating ScraperAPI is to swap their `page.goto()` URL for the ScraperAPI endpoint URL:

javascript
// ❌ This seems logical but doesn't actually work well
await page.goto(`http://api.scraperapi.com/?api_key=YOUR_KEY&url=https://target.com`);


The issue is subtle but fatal: when Puppeteer loads that URL, it gets back the HTML of the target page — but all relative URLs on that page (like `/static/main.css` or `/api/data.json`) now point to `api.scraperapi.com/static/main.css` instead of `target.com/static/main.css`. Assets won't load, navigation breaks, and any relative link clicks do nothing useful.

The result is that you get a broken, partially rendered page that defeats the whole point of using a headless browser in the first place.

---

**The Right Way: Proxy Mode**

The correct integration uses ScraperAPI as a proxy rather than an endpoint. Puppeteer has first-class proxy support built in — you pass the proxy details at browser launch time, authenticate on the page object, and then use Puppeteer exactly as you normally would. All traffic, including asset fetches and navigation, routes through the proxy automatically.

Here's your boilerplate for the full integration:

javascript
const puppeteer = require('puppeteer');

// ScraperAPI proxy configuration
const PROXY_USERNAME = 'scraperapi';
const PROXY_PASSWORD = 'YOUR_API_KEY'; // ← Replace with your actual API key
const PROXY_SERVER   = 'proxy-server.scraperapi.com';
const PROXY_PORT     = '8001';

const PAGE_URL = 'https://quotes.toscrape.com';

const main = async () => {
  const browser = await puppeteer.launch({
    ignoreHTTPSErrors: true, // Required — ScraperAPI uses its own SSL cert
    args: [
      `--proxy-server=http://${PROXY_SERVER}:${PROXY_PORT}`
    ]
  });

  const page = await browser.newPage();

  // Authenticate the proxy connection
  await page.authenticate({
    username: PROXY_USERNAME,
    password: PROXY_PASSWORD,
  });

  await page.goto(PAGE_URL, { waitUntil: 'networkidle0' });

  const html = await page.content();
  console.log(html.substring(0, 500)); // Preview first 500 chars

  await browser.close();
};

main();


Two things to pay attention to here:

**`ignoreHTTPSErrors: true`** is not optional. ScraperAPI intercepts your HTTPS traffic (that's how proxy mode works), and Chromium will throw SSL errors on every request without this flag. Every tutorial that skips this step is the reason you end up with a mysterious `net::ERR_CERT_AUTHORITY_INVALID` and thirty minutes of confused debugging.

**`page.authenticate()`** handles the proxy auth handshake. The username is always `scraperapi` (literally that string) and the password is your API key from the dashboard. Without this, every request returns a 407 Proxy Authentication Required.

Once those two pieces are in place, everything else in your Puppeteer script works exactly the same as before. Navigation, click events, form inputs, `waitForSelector`, screenshots — all of it. The proxy is transparent from Puppeteer's perspective.

---

**Enabling JavaScript Rendering and Bot Bypass**

The basic proxy mode gets you far, but some targets need JavaScript rendering explicitly enabled or require a premium bypass for Cloudflare/Datadome protection. ScraperAPI handles this through proxy username parameters — you encode your settings into the username string rather than URL params.

Here's how to enable JavaScript rendering in proxy mode:

javascript
// Enable JS rendering via the proxy username
const PROXY_USERNAME = 'scraperapi.render=true';
const PROXY_PASSWORD = 'YOUR_API_KEY';


You can stack parameters like this:

javascript
// JS rendering + premium proxies
const PROXY_USERNAME = 'scraperapi.render=true.premium=true';

// JS rendering + ultra premium (for the hardest targets)
const PROXY_USERNAME = 'scraperapi.render=true.ultra_premium=true';

// Target a specific country (Business plan and above)
const PROXY_USERNAME = 'scraperapi.country_code=us';


These parameters affect your credit cost per request (more on that in the pricing section), so only enable what your target actually needs.

---

**ScraperAPI's Rendering Instruction Set — When You Need Full Page Interaction**

There's a middle ground worth knowing about: ScraperAPI's Rendering Instruction Set. This lets you define a sequence of browser actions (type in a search box, wait for a selector to appear, click a button) in JSON, send it as a header with your API request, and ScraperAPI's server-side browser executes the whole sequence for you.

This is especially useful when you want the result of page interaction without managing a local Puppeteer instance at all:

javascript
import fetch from 'node-fetch';

const API_KEY = 'YOUR_API_KEY';
const PAGE_URL = 'https://remoteok.com';

const INSTRUCTIONS = [
  { type: 'input', selector: { type: 'css', value: 'input.search' }, value: 'nodejs developer' },
  { type: 'wait_for_selector', selector: { type: 'css', value: '.search-filter-results' } },
  { type: 'click', selector: { type: 'css', value: '.search-filter-results div:first-child' } }
];

const response = await fetch(`https://api.scraperapi.com?url=${PAGE_URL}`, {
  method: 'GET',
  headers: {
    'x-sapi-api_key': API_KEY,
    'x-sapi-render': 'true',
    'x-sapi-instruction_set': JSON.stringify(INSTRUCTIONS)
  }
});

const html = await response.text();


This offloads browser management entirely to ScraperAPI's infrastructure. You get the post-interaction HTML back without running Chromium locally. For high-volume jobs where you're spinning up many parallel browser instances, this can be significantly cheaper to operate than managing your own Puppeteer fleet.

---

**Advanced: Combining Puppeteer with Cheerio for Data Extraction**

Once you're getting clean HTML back through ScraperAPI, you'll typically want to parse and extract structured data from it. Cheerio is the standard choice here — it gives you a jQuery-style API for server-side HTML parsing:

javascript
const puppeteer = require('puppeteer');
const cheerio   = require('cheerio');
const fs        = require('fs');

const PROXY_USERNAME = 'scraperapi';
const PROXY_PASSWORD = 'YOUR_API_KEY';
const PROXY_SERVER   = 'proxy-server.scraperapi.com';
const PROXY_PORT     = '8001';

const PAGE_URL = 'https://quotes.toscrape.com';

const main = async () => {
  const browser = await puppeteer.launch({
    ignoreHTTPSErrors: true,
    args: [`--proxy-server=http://${PROXY_SERVER}:${PROXY_PORT}`]
  });

  const page = await browser.newPage();
  await page.authenticate({ username: PROXY_USERNAME, password: PROXY_PASSWORD });
  await page.goto(PAGE_URL, { waitUntil: 'networkidle0' });

  const html = await page.content();
  await browser.close();

  // Parse with Cheerio
  const $ = cheerio.load(html);
  const quotes = [];

  $('.quote').each((_, el) => {
    quotes.push({
      text:   $(el).find('.text').text(),
      author: $(el).find('.author').text(),
      tags:   $(el).find('.tag').map((_, t) => $(t).text()).get()
    });
  });

  console.log(`Extracted ${quotes.length} quotes`);
  fs.writeFileSync('quotes.json', JSON.stringify(quotes, null, 2));
};

main();


This pattern — Puppeteer for rendering + Cheerio for parsing — is the standard stack for dynamic content scraping with ScraperAPI. It keeps concerns cleanly separated and makes the extraction logic easy to test independently.

---

**Understanding the Credit System Before You Scale**

This is the part most people skip, then regret at scale.

Every ScraperAPI request costs a certain number of credits, and that number is not always 1. The base rate for a standard unprotected page is 1 credit — but credits multiply based on the target domain and any parameters you add.

| Target Type | Credit Cost |
|---|---|
| Standard HTML pages | 1 credit |
| Amazon | 5 credits |
| Google / Bing (all subdomains) | 25 credits |
| LinkedIn | 30 credits |
| + `render=true` (JS rendering) | +10 credits |
| + `premium=true` | +10 credits |
| + `ultra_premium=true` | +30 credits |
| + `premium=true` + `render=true` | 25 credits total |
| + `ultra_premium=true` + `render=true` | 75 credits total |
| Cloudflare / Datadome / PerimeterX bypass | +10 credits |

The practical implication: a Hobby plan's 100,000 credits gets you 100,000 requests against a plain blog, but only 6,666 requests against Amazon with JS rendering on (`5 + 10 = 15` credits each). Running the Domain Multiplier in your dashboard against your actual targets before committing to a plan is genuinely worth doing — it takes five minutes and saves you from subscribing to the wrong tier.

The one genuinely nice detail in ScraperAPI's billing: **you only pay for successful requests** (200 and 404 responses). Failed scrapes don't consume credits. If ScraperAPI can't get through a site's defenses, you don't pay for the attempt.

---

**ScraperAPI Plans — Full Comparison Table**

ScraperAPI offers a 7-day free trial with 5,000 credits, no credit card required. After that, paid plans cover everything from solo developer projects to enterprise-scale infrastructure. Annual billing knocks 10% off all tiers automatically.

| Plan | Monthly Price | Annual Price | API Credits/Month | Concurrent Threads | Geotargeting | Sign Up |
|---|---|---|---|---|---|---|
| **Free Trial** | $0 (7 days) | — | 5,000 (one-time) | 5 | — |  [Start Free Trial](https://www.scraperapi.com/?fp_ref=coupons) |
| **Hobby** | $49/mo | $44.10/mo | 100,000 | 20 | US & EU only |  [Get Hobby Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Startup** | $149/mo | $134.10/mo | 1,000,000 | 50 | US & EU only |  [Get Startup Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Business** | $299/mo | $269.10/mo | 3,000,000 | 100 | Global |  [Get Business Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Scaling** ⭐ | $475/mo | $427.50/mo | 5,000,000 | 200 | Global + PAYG |  [Get Scaling Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Professional** | $975/mo | $877.50/mo | 10,500,000 | 300 | Global + PAYG |  [Get Professional Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Advanced** | $1,975/mo | $1,777.50/mo | 21,500,000 | 500 | Global + PAYG |  [Get Advanced Plan](https://www.scraperapi.com/?fp_ref=coupons) |
| **Enterprise** | Custom | Custom | 22M+ | 500+ | Global + PAYG |  [Contact Sales](https://www.scraperapi.com/?fp_ref=coupons) |

A few things worth flagging in that table that the pricing page doesn't make obvious:

**Geotargeting is a Business-tier feature.** If you need to proxy through Japan, Brazil, Southeast Asia, or anywhere outside the US and EU, the Hobby and Startup plans don't cover it. You need Business or above.

**Pay-as-you-go overflow is only available from Scaling upward.** On Hobby, Startup, and Business, if you exhaust your credits before the month resets, you have to either upgrade or stop scraping. There's no graceful overflow billing until you hit the Scaling tier.

**Credits don't carry over.** Whatever you don't use resets at renewal. Size your plan to your actual monthly volume.

**Analytics history** is capped at 30 days on Hobby and Startup. Business and above get unlimited history in the dashboard.

---

**Which Plan Should You Actually Pick?**

**Hobby ($49/mo)** makes sense if you're building a personal project, validating a startup idea, or doing any kind of moderate-volume scraping against non-gated sites. One hundred thousand credits covers a lot of ground if your targets are plain HTML pages. If you're touching Amazon or Google, run your numbers first — the multipliers will eat into that 100k faster than you expect.

**Startup ($149/mo)** is for people past the "is this project real" phase. One million credits with 50 concurrent threads is a meaningful step up, and at this point you're either running an agency job or a small SaaS product with real scraping requirements. Still US/EU-only for geo, which matters for some projects.

**Business ($299/mo)** is where global geotargeting unlocks, and it's also where unlimited analytics history kicks in — worth noting if you need historical visibility into your scraping jobs. This is the entry point for production-grade infrastructure that other systems in your stack depend on.

**Scaling and above** are for teams past the "which plan" question. The key addition here is PAYG overflow — you don't get hard-capped mid-month if your volume spikes, which matters a lot for reliability when scraping at scale.

---

**Common Issues and How to Fix Them**

**SSL errors on every request:** You likely forgot `ignoreHTTPSErrors: true` in your `puppeteer.launch()` config. This is the most common gotcha with proxy-mode integration and the fix is one line.

**Getting 407 Proxy Authentication Required:** Your `page.authenticate()` call is missing, incorrectly placed, or using the wrong credentials. Double-check that you're calling it on the page object after `browser.newPage()` and before `page.goto()`, that the username is literally `scraperapi` (not your email), and that your API key is correct.

**Assets not loading / broken page rendering:** You may be accidentally using the API endpoint method instead of proxy mode, or there's a timing issue with how Puppeteer waits for the page. Use `waitUntil: 'networkidle0'` for dynamic content-heavy pages.

**Credits draining faster than expected:** Check the Domain Multiplier in your ScraperAPI dashboard. You're likely hitting a domain with a higher credit multiplier than you realized, or you have `render=true` enabled on requests that don't actually need JS rendering. Disable rendering on static pages to cut costs significantly.

**Stealth mode needs:** If basic proxy mode still isn't enough for a particularly aggressive target, add `puppeteer-extra-plugin-stealth` on top:

javascript
const puppeteer    = require('puppeteer-extra');
const StealthPlugin = require('puppeteer-extra-plugin-stealth');

puppeteer.use(StealthPlugin());

const browser = await puppeteer.launch({
  ignoreHTTPSErrors: true,
  args: [`--proxy-server=http://proxy-server.scraperapi.com:8001`]
});


Combining ScraperAPI's proxy rotation with Puppeteer Stealth's fingerprint masking covers a wide range of anti-bot scenarios.

---

**Putting It Together**

The short version: using ScraperAPI with Puppeteer means two things — setting it up as a proxy at browser launch, and authenticating on the page object. Those two steps are what most guides either get wrong or leave half-explained.

Once it's wired correctly, you get ScraperAPI's entire infrastructure (40M+ IP pool, CAPTCHA handling, automatic retries, geo targeting) working transparently behind your existing Puppeteer code. Your scraper looks the same; the bit that breaks on protected sites stops breaking.

The free trial is 5,000 credits with no credit card required — enough to run meaningful tests against your actual target sites, not just a toy example. Run the Domain Multiplier on your targets first, figure out your real credit cost per request, and you'll know exactly which plan matches your workload before you pay for anything.

👉 [Start your free ScraperAPI trial — 5,000 credits, no card needed](https://www.scraperapi.com/?fp_ref=coupons)
