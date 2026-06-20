# Python Requests Proxy Rotation: How to Avoid Getting Blocked, Build a Rotating Proxy Pool, and When to Use an API Instead (Includes ScraperAPI Plan Breakdown)

*This article includes affiliate links. If you sign up through one of the links below, we may earn a commission at no extra cost to you.*

If you've spent any time scraping with Python's `requests` library, you already know the drill. Your script runs great for the first fifty requests. Then suddenly: 403s, CAPTCHAs, or your IP just stops getting responses at all. The site didn't change — you got flagged. This is the single most common wall people hit when scaling a scraper past "toy project" size, and the fix is proxy rotation.

This guide walks through what proxy rotation actually does, how to build it yourself with plain Python, where that DIY approach breaks down, and what it looks like to hand the problem off to a proxy API instead.

## Why a Single Proxy (or No Proxy) Stops Working

Every request you send carries an IP address. Sites watch for patterns: too many requests from one IP in too short a window, requests with no referrer or cookies, requests hitting endpoints in a suspiciously uniform order. Once a pattern looks automated, the site can rate-limit you, serve a CAPTCHA, or block the IP outright.

A single proxy just moves the problem — you've swapped your IP for one IP, and that one IP still gets flagged once you push enough volume through it. Real rotation means cycling through *many* IPs so no single one accumulates enough requests to look suspicious.

## Building Basic Proxy Rotation with `requests`

Here's the minimal pattern: a list of proxies, picked at random per request.

python
import random
import requests

proxies_list = [
    "http://user:pass@proxy1.example.com:8000",
    "http://user:pass@proxy2.example.com:8000",
    "http://user:pass@proxy3.example.com:8000",
]

def get_with_rotation(url):
    proxy = random.choice(proxies_list)
    proxies = {"http": proxy, "https": proxy}
    return requests.get(url, proxies=proxies, timeout=10)

response = get_with_rotation("https://example.com")
print(response.status_code)


This works for a quick test, but it's fragile in a few specific ways worth calling out.

### Add retries when a proxy fails

Proxies die mid-session constantly — they get blacklisted, time out, or just go offline. Wrap requests so a dead proxy doesn't kill your whole run:

python
def get_with_retries(url, proxies_list, max_attempts=5):
    attempted = set()
    for _ in range(max_attempts):
        available = [p for p in proxies_list if p not in attempted]
        if not available:
            break
        proxy = random.choice(available)
        attempted.add(proxy)
        try:
            resp = requests.get(
                url,
                proxies={"http": proxy, "https": proxy},
                timeout=10,
            )
            if resp.status_code == 200:
                return resp
        except requests.exceptions.RequestException:
            continue
    raise Exception(f"All proxy attempts failed for {url}")


### Use a session per proxy when you need cookies to stick

If the target site requires login state or session cookies, randomizing proxies per-request will break that — the site sees the same cookies suddenly coming from a different IP, which is its own red flag. Pin one proxy per session instead:

python
session = requests.Session()
session.proxies = {"http": proxy, "https": proxy}
# reuse `session` for every request in this logical "user session"


### Rotate user agents alongside IPs

IP rotation alone isn't enough if every request carries the same `User-Agent` string. Pair it with a rotating header set:

python
user_agents = [
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
    "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/605.1.15",
]

headers = {"User-Agent": random.choice(user_agents)}
resp = requests.get(url, headers=headers, proxies=proxies)


### Throttle yourself on purpose

Counterintuitively, going *slower* often gets you further. Add jittered delays between requests instead of hammering a target as fast as your code allows:

python
import time
time.sleep(random.uniform(1.5, 4.0))


## Where the DIY Approach Breaks Down

The code above is genuinely fine for small jobs. Where it falls apart is scale and target difficulty:

- **Free/public proxy lists are mostly dead on arrival.** Most public proxies are slow, already blacklisted, or logging your traffic. You generally need paid proxy access for anything serious.
- **Residential and mobile IPs cost real money and require their own rotation infrastructure.** Datacenter IPs get detected fast on harder targets (Amazon, Google, social platforms).
- **CAPTCHA solving and JavaScript rendering are entire side-projects on their own.** Rotating IPs doesn't help if the page never finishes rendering or a CAPTCHA blocks every fifth request.
- **Maintaining proxy health (testing, removing dead ones, re-balancing load) becomes its own ongoing job** once you're running thousands of requests a day.

This is the point where a lot of people switch from "rolling my own proxy pool" to "paying for a proxy API that handles rotation, retries, and CAPTCHA-solving behind one endpoint."

## Using a Proxy API Instead: ScraperAPI as an Example

[ScraperAPI](https://www.scraperapi.com/?fp_ref=coupons) is one of the more established services in this space — you send it a URL, it returns rendered HTML, and the rotation, retries, and CAPTCHA handling happen on their end across a large IP pool. With `requests`, integration is just a different base URL:

python
import requests

API_KEY = "your_api_key"
target_url = "https://example.com"

payload = {"api_key": API_KEY, "url": target_url}
response = requests.get("https://api.scraperapi.com/", params=payload)
print(response.text)


No proxy list to maintain, no retry logic of your own to debug at 2 a.m. The tradeoff is straightforward: you're paying per request (in "credits," which vary by how hard the target is to scrape) instead of paying in your own engineering time.

### Current ScraperAPI plans

| Plan | Price | API Credits/mo | Concurrent Threads | Geotargeting | Best for |
|---|---|---|---|---|---|
| Hobby | $49/mo ($44.10/mo billed annually) | 100,000 | 20 | US & EU | Small projects, personal use |
| Startup | $149/mo ($134.10/mo billed annually) | 1,000,000 | 50 | US & EU | Low-volume workflows |
| Business | $299/mo ($269.10/mo billed annually) | 3,000,000 | 100 | Country-level (global) | Production-grade, moderate scale |
| Scaling | $475/mo ($427.50/mo billed annually) | 5,000,000 | 200 | Country-level (global) | Growing scraping operations |
| Professional | $975/mo ($877.50/mo billed annually) | 10,500,000 | 300 | Country-level (global) | Recurring, high-volume jobs |
| Advanced | $1,975/mo ($1,777.50/mo billed annually) | 21,500,000 | 500 | Country-level (global) | Continuous, multi-source pipelines |
| Enterprise | Custom | 22,000,000+ | 500+ | Country-level (global) | Full custom setups, dedicated support |

👉 [Compare plans and start a free trial](https://www.scraperapi.com/?fp_ref=coupons)

A free tier (1,000 credits, max 5 concurrent connections, no card required) is also available if you just want to test integration before committing — 👉 [check the current free trial offer here](https://www.scraperapi.com/?fp_ref=coupons).

A few things worth knowing before you pick a tier:

- **Credits aren't 1:1 with requests.** Harder targets (JS-rendered pages, sites needing "ultra premium" proxies) cost more credits per request than a simple static page. Budget for that when estimating which plan covers your volume.
- **All tiers, including Hobby, get the same core feature set** — JS rendering, premium proxies, CAPTCHA/anti-bot handling, automatic retries, rotating proxy pools. The differences between tiers are credit volume, concurrency, and geotargeting granularity, not feature gating.
- **Scaling and above support pay-as-you-go overage**, so you're not hard-capped if you burst past your monthly allotment.

## Quick Decision Guide

If you're trying to decide between rolling your own rotation and paying for an API layer, it usually comes down to three questions:

1. **How many requests per day, realistically?** A few hundred a day on easy targets — DIY rotation with a handful of paid proxies is fine. Thousands a day on harder targets — an API layer saves real time.
2. **Are the targets JS-heavy or CAPTCHA-protected?** If yes, you're going to end up needing headless browser rendering and CAPTCHA solving regardless, which is most of what you're paying a proxy API for in the first place.
3. **Is your time better spent on the scraper logic or the infrastructure underneath it?** If the scraping itself is incidental to a larger project, outsourcing the proxy layer usually pays for itself fast.

## Bottom Line

Basic proxy rotation in `requests` is simple to write — a list, a random choice, a retry loop. It gets you through small jobs without spending a dollar. The moment you're scraping at real volume against sites that actively fight back, the maintenance burden of your own proxy pool starts costing more than a managed API would. 👉 [If you want to skip the proxy maintenance entirely, ScraperAPI's free trial is a low-risk way to see whether the managed approach is worth it for your use case](https://www.scraperapi.com/?fp_ref=coupons).
