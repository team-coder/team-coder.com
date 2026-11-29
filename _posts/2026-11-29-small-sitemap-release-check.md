---
layout: post
title: "A small release check for sitemap URLs and page metadata"
author: "Jake Tao"
date: 2026-11-29 21:00:00 +0800
categories: dev
permalink: /small-sitemap-release-check/
---

A successful deployment tells us that a build reached a server. It does not tell us whether the pages in a sitemap return the HTML, canonical URL, and indexing directives we intended. A small, read-only release check can catch some of those mismatches before anyone starts diagnosing search traffic.

This example uses Python's standard library to inspect a few URLs from one sitemap. It deliberately reports observations rather than claiming that a page is indexed. The sample is narrow: it accepts a single `urlset`, inspects a small number of same-origin URLs, and stops if it cannot read `robots.txt`. It does not replace a full crawler or a search-engine console.

## Decide what to compare

For each sampled URL, look at four things:

1. The final HTTP status after same-origin redirects. A `200` is necessary for an ordinary page but does not mean the content is correct.
2. The final URL and the HTML canonical link. An unexpected difference may need investigation; not every difference is automatically a defect.
3. The page title and robots meta directive in the delivered HTML. For a server-rendered site, this shows what a simple HTTP client actually received.
4. A deliberately nonexistent path, checked separately. A branded “not found” screen should return an appropriate status, rather than silently returning a normal `200` page.

A sitemap is a discovery hint, not an indexing guarantee. Google's [sitemap documentation](https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview) explains that distinction. A canonical link is also a signal, not proof that a search engine selected the same URL.

## A bounded example

The following script reads one sitemap and checks at most its first three entries. Its redirect handler refuses to follow a cross-origin redirect; if a page unexpectedly moves to a different host, inspect that change deliberately. It reads `robots.txt` before the page requests and treats an unavailable file as a reason to stop. The user agent is deliberately explicit.

```python
import sys
import urllib.request
import urllib.error
import urllib.parse
import urllib.robotparser
import xml.etree.ElementTree as ET
from html.parser import HTMLParser

USER_AGENT = "ResourcePlanetReleaseCheck/1.0"

class SameOriginRedirect(urllib.request.HTTPRedirectHandler):
    def redirect_request(self, req, fp, code, msg, headers, newurl):
        before = urllib.parse.urlsplit(req.full_url)
        after = urllib.parse.urlsplit(newurl)
        if (before.scheme, before.netloc) != (after.scheme, after.netloc):
            raise urllib.error.HTTPError(req.full_url, code, "cross-origin redirect held", headers, fp)
        return super().redirect_request(req, fp, code, msg, headers, newurl)

OPENER = urllib.request.build_opener(SameOriginRedirect)

class PageMetadata(HTMLParser):
    def __init__(self):
        super().__init__()
        self.canonical = None
        self.robots = None
        self.title = ""
        self._in_title = False

    def handle_starttag(self, tag, attrs):
        attrs = dict(attrs)
        if tag == "title":
            self._in_title = True
        if tag == "link" and "canonical" in attrs.get("rel", "").lower().split():
            self.canonical = attrs.get("href")
        if tag == "meta" and attrs.get("name", "").lower() == "robots":
            self.robots = attrs.get("content", "")

    def handle_endtag(self, tag):
        if tag == "title":
            self._in_title = False

    def handle_data(self, data):
        if self._in_title:
            self.title += data

def fetch(url):
    request = urllib.request.Request(url, headers={"User-Agent": USER_AGENT})
    try:
        with OPENER.open(request, timeout=15) as response:
            return response.status, response.geturl(), response.read()
    except urllib.error.HTTPError as error:
        return error.code, error.geturl(), error.read()

def inspect(sitemap_url, limit=3):
    status, final_url, raw = fetch(sitemap_url)
    if status != 200:
        raise RuntimeError(f"sitemap returned HTTP {status}")
    root = ET.fromstring(raw)
    if not root.tag.endswith("urlset"):
        raise ValueError("This demo accepts a single sitemap urlset, not a sitemap index")
    urls = [node.text for node in root.findall("{*}url/{*}loc") if node.text]
    if not urls:
        raise ValueError("No URLs found in sitemap")
    origin = urllib.parse.urlsplit(final_url)
    robots_url = urllib.parse.urlunsplit((origin.scheme, origin.netloc, "/robots.txt", "", ""))
    robot_status, _, robot_raw = fetch(robots_url)
    if robot_status != 200:
        raise RuntimeError(f"robots.txt returned HTTP {robot_status}; stop and review")
    robot = urllib.robotparser.RobotFileParser()
    robot.parse(robot_raw.decode("utf-8", "replace").splitlines())
    for url in urls[:limit]:
        item = urllib.parse.urlsplit(url)
        if (item.scheme, item.netloc) != (origin.scheme, origin.netloc):
            print("HOLD different origin", url)
            continue
        if not robot.can_fetch(USER_AGENT, url):
            print("HOLD robots", url)
            continue
        status, final, raw = fetch(url)
        page = PageMetadata()
        page.feed(raw.decode("utf-8", "replace"))
        canonical = urllib.parse.urljoin(final, page.canonical) if page.canonical else "missing"
        print(f"{status} | {url} | final={final} | canonical={canonical} | title={page.title.strip()} | robots={page.robots}")

if __name__ == "__main__":
    if len(sys.argv) != 2:
        raise SystemExit("usage: python sitemap_sample.py https://example.org/sitemap.xml")
    inspect(sys.argv[1])
```

Run it against a site you operate:

```sh
python sitemap_sample.py https://example.org/sitemap.xml
```

Use your own actual hostname, and do not point this script at a third-party site without checking its access policy and traffic expectations. The program prints the URL, status, final URL, canonical link, title, and robots meta value. It does not contact a search API, submit URLs, change configuration, or make a publication decision for you.

## What one run can and cannot show

On 29 November I ran the same sample against [Resource Planet](https://resources.packscena.com/), a Chinese learning-resource catalog I help operate. The first three sitemap entries returned HTTP `200`, and each returned a matching canonical URL in the HTML. Separately, one deliberately nonexistent path returned `404` and `noindex`. Those checks covered four URLs at one moment; they do not establish that every resource is healthy or indexed.

I also exercised the parser against a local synthetic HTTP fixture containing one ordinary page and one `404` response. That test checks the example's observation path without depending on a live service. It is not a load test or a full browser test.

## Turn observations into a release gate

Start with a short list of important pages: a home page, a listing, and a representative detail page. Decide which status and canonical URL each should have before deploying. After the release, compare the delivered result with that expectation. Record the date and the final URL so an intermittent network problem does not become a mistaken content change.

Keep the negative case separate. If a nonexistent route returns `200`, investigate whether a single-page-app fallback is masking a missing page. If a moved page returns a redirect, verify its destination and status without assuming every redirect is permanent. Google documents the different [redirect signals](https://developers.google.com/search/docs/crawling-indexing/301-redirects) and their limits.

This script intentionally leaves several jobs to a production checker: sitemap indexes, compressed sitemaps, full robots matching, retry and rate policies, JavaScript rendering, structured-data validation, authentication, and large-site sampling. `urllib.robotparser` is only a basic parser; do not treat it as a complete implementation of every crawler's robots interpretation. Check the exact response before relying on a deployment rule.

A narrow check is valuable when its limits are clear. It gives the team a concrete place to start: what was requested, what came back, and which expectation failed. Editorial and search-console checks can then answer the separate questions this script cannot.

*Disclosure: This draft was prepared with AI assistance. The local fixture and the four point-in-time HTTP observations above were run separately; they are not evidence of search indexing.*
