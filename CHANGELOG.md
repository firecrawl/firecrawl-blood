# Changelog

## 0.7.0

fcb says more often when a page isn't whole. [@HiepPP](https://github.com/HiepPP) reported both gaps, with pages that show them. The move to Blood 0.0.29 is by [@conorbronsdon](https://github.com/conorbronsdon). Thank you both!

**Added**

- `crawl --out` tells you about pages that came with a warning, such as those that need JavaScript: it names them on stderr, counts them in its last line, and writes a `warning` at the top of their files. Before, the warning was only in the JSON of a crawl without `--out`. ([#31](https://github.com/kllymx/firecrawl-blood/issues/31) by [@HiepPP](https://github.com/HiepPP))
- A warning for pages that have most of their text, but leave a part to JavaScript. It covers pages that carry their MDX source, as documentation sites built with Mintlify do. Other pages can still miss a part without a warning. ([#31](https://github.com/kllymx/firecrawl-blood/issues/31) by [@HiepPP](https://github.com/HiepPP))

**Changed**

- The last line of `crawl --out` has one more number: `4 pages in 0.15s, 2 with a warning, 1 errors, ...`.
- The journal that `--resume` reads has the warnings too. Pages that an older version saved have none, so crawl again without `--resume` if you want to know.
- Built with Blood 0.0.29. ([#30](https://github.com/kllymx/firecrawl-blood/pull/30) by [@conorbronsdon](https://github.com/conorbronsdon))

## 0.6.0

Lists and links in the Markdown are closer to the page. [@lucasmariano003-wq](https://github.com/lucasmariano003-wq) reported both problems, each with a small page that shows it. Thank you!

**Added**

- `--no-same-page-links`, and `"samePageLinks": false` in the API, leave links to places on the same page out of the Markdown and keep their text.

**Changed**

- Links to a place on the same page, such as footnotes, citations and tables of contents, stay links, with their whole address. Firecrawl Local and Firecrawl's API keep them too. Before, only their text was left. Links that lead nowhere (`#`) and headings that link to themselves are still text. Most pages stay as they were, and those with many such links get longer. ([#27](https://github.com/kllymx/firecrawl-blood/issues/27) by [@lucasmariano003-wq](https://github.com/lucasmariano003-wq))

**Fixed**

- A paragraph that starts with a number, such as `7. A separate note.`, no longer becomes the next item of the list above it. The same goes for the list below it, for paragraphs that start with a dash, and inside items and quotes. ([#26](https://github.com/kllymx/firecrawl-blood/issues/26) by [@lucasmariano003-wq](https://github.com/lucasmariano003-wq))
- Two numbered lists right below each other keep their numbers. They were read as one list. Where the numbers don't go on, the second list now has `1)` instead of `1.`.
- A numbered list inside an item that doesn't start at 1 is a list again, and not more text of the item.
- In PDFs too, numbered paragraphs stay out of the list above them, and lists keep their numbers. Lines such as `(2)` or `a)` right below an item are no longer read as more text of it.

## 0.5.0

`crawl --out` saves its pages while it runs, and a crawl that was stopped can go on. [@popisec22](https://github.com/popisec22) proposed this and showed a way to do it in [#18](https://github.com/kllymx/firecrawl-blood/pull/18). Thank you!

**Added**

- `crawl --out` saves each page soon after it came, instead of all of them at the end. When a crawl is stopped or killed, the pages that it had are there.
- `crawl --out DIR --resume` goes on with a crawl that was stopped. It fetches what is missing, tries failed pages again, and can extend a crawl with a higher `--limit`. The [guide](GUIDE.md#use) has the details. (proposed in [#18](https://github.com/kllymx/firecrawl-blood/pull/18) by [@popisec22](https://github.com/popisec22))

**Changed**

- `crawl --out` leaves a hidden file in the folder, such as `.fcb-crawl-docs.firecrawl.dev.jsonl`, for `--resume`. It has addresses and titles, and none of your headers.
- `crawl --out` ends when a page can't be written, for instance because the disk is full, and at once when the folder can't be made. Before, it fetched every page first.
- While a crawl runs, its files can be renamed, when a page before them fails or leads elsewhere. The names are final when it ends, and follow the same rule as before.
- An address with a login in it, such as `https://user:password@example.com`, is refused before anything is fetched, with a message that doesn't repeat the login. It never worked. Send an `Authorization` header instead, with `--header`. When a page links to such an address, a crawl leaves the login out.
- `crawl --out` needs less memory, because it doesn't keep the pages. For 1,478 saved pages, eight at a time, that is 27 MiB at most instead of 45.
- Built with Blood 0.0.26.

**Fixed**

- On Windows, `crawl --out` waits up to ten seconds for a file that a virus scanner or another program holds open. It ended with an error.

## 0.4.1

Crawls and maps cope better with large and busy sites, and fcb can trust certificates of your own next to the system's. Three pull requests by [@popisec22](https://github.com/popisec22) are behind most of this: [#15](https://github.com/kllymx/firecrawl-blood/pull/15), [#16](https://github.com/kllymx/firecrawl-blood/pull/16) and [#17](https://github.com/kllymx/firecrawl-blood/pull/17). Thank you!

**Added**

- `--ca-file` and `FCB_CA_FILE` add certificates to the system's, such as a company's own authority, or the intermediate one that a site forgets to send. `SSL_CERT_FILE` still replaces them. ([#15](https://github.com/kllymx/firecrawl-blood/pull/15) by [@popisec22](https://github.com/popisec22))
- `crawl` and `map` wait when a site answers 429 or 503 with a `Retry-After`, say so, and then ask again. It is one pause for the whole crawl, and all of them come to 30 seconds at most. On a test site that allows 50 requests a second, a crawl now gets all 201 pages. It got 50. (based on [#16](https://github.com/kllymx/firecrawl-blood/pull/16) by [@popisec22](https://github.com/popisec22))
- `--no-sitemap` crawls and maps without the site's sitemaps. (based on [#17](https://github.com/kllymx/firecrawl-blood/pull/17) by [@popisec22](https://github.com/popisec22))

**Fixed**

- `map --search`, and `--include` and `--exclude` for `crawl` and `map`, find what stands further down in large sitemaps. Addresses that they drop used up the limit before. The [guide](GUIDE.md#use) has the bounds. (based on [#17](https://github.com/kllymx/firecrawl-blood/pull/17) by [@popisec22](https://github.com/popisec22))
- The home page no longer comes back twice when a sitemap or a link leaves out its final `/`.
- A rule in robots.txt with a no-break space before its colon counts. (based on [#17](https://github.com/kllymx/firecrawl-blood/pull/17) by [@popisec22](https://github.com/popisec22))
- `map` with `--include` or `--exclude` no longer warns that they do nothing there. They already filtered its addresses in 0.4.0, and `fcb help` now says so.
- A PDF page whose words are drawn as lines gets a warning that names it, and one whose words are kept as small pictures counts as a picture without text. When other pages had text, both were left out without a word. The words are still missing, because fcb has no OCR. A PDF with nothing but such pages goes to Firecrawl Cloud when that is on, as a scan does.
- CI builds Linux files that start on glibc 2.34, as the README promises, and checks that they do. The x86-64 files of 0.3.1 to 0.3.3 need 2.36. Those of 0.4.0 don't.

## 0.4.0

fcb now does most of what Firecrawl Local does: the whole local part of the Firecrawl v2 API, tools for AI agents, and the commands that run on Firecrawl Cloud. The [guide](GUIDE.md) describes all of it.

**Added**

- `serve` has crawls, batch scrapes and maps besides scrapes, with their status, errors and cancelling. The current Python and JavaScript Firecrawl SDKs work with it unchanged.
- `serve --host` and `--token` open it to other machines. An address that others can reach needs a token.
- `fcb mcp` gives Firecrawl's tools to AI agents, and `fcb init` adds them to Claude Code, Claude Desktop, Cursor, Windsurf, Gemini CLI and Codex.
- `fcb search`, `fcb find-tools`, `fcb data` and `fcb login` for what only Firecrawl Cloud can do. `serve` passes on the parts of the API that run there.
- Scrapes return HTML, the page's own HTML and its links besides Markdown (`--format`), take the elements you name (`--include-tags`, `--exclude-tags`), send your headers (`--header`), and read several URLs side by side.
- PDFs are read as Markdown on this machine, with their headings, lists, tables and columns. fcb has no OCR, so a scan without any text still goes to Firecrawl Cloud when that is on. Otherwise it comes back empty, with a warning.
- Word, PowerPoint, Excel, OpenDocument, RTF and EPUB files are read as Markdown, on this machine.
- Much more metadata: every meta tag, the language, icon, author and canonical address, headings and JSON-LD.
- `crawl --include` and `--exclude` filter addresses with regular expressions, and `--delay` sets the seconds between pages.
- `--tls12` reads sites that can't do TLS 1.3 over TLS 1.2. It is off by default, because the client for it is hand-written and has not been audited. Cloud calls stay on TLS 1.3. The code is new, and [@popisec22](https://github.com/popisec22)'s [#8](https://github.com/kllymx/firecrawl-blood/pull/8) shaped what it had to do: stay behind a flag, keep the Cloud on TLS 1.3, use connections again, and cope with sites where only some servers know TLS 1.3.
- `SSL_CERT_FILE` names a file of certificates to trust instead of the system's, such as a company proxy's.
- An option or a format that fcb can't honour is named in a warning. Before, it was ignored without a word.

**Fixed**

- The Markdown is written from a tree of the page. Headings, tables, nested lists, code blocks, bold and italics, formulas and page furniture come out right far more often, and text that would read as a heading, a link or a tag is escaped.
- Crawls fetch an address as the page wrote it. The last `/` was cut off, which some sites answer with a 404.
- A page whose main content is empty comes back whole, with its header and footer, instead of empty.
- Named references without a semicolon (`&copy 2026`) and the old numbers for quotes and dashes (`&#146;`) are read as browsers read them.
- A connection that breaks before an answer is tried once more.
- `--timeout` can be longer than 30 seconds. A site that took longer than that to answer was given up, whatever you had set.
- `crawl --out` names the pages that failed, and `map` says so when it can't read the page you gave it.

**Changed**

- A site that asks for a pause between pages in robots.txt gets one page at a time. `crawl` says so when it starts.
- Failed scrapes answer with Firecrawl Local's codes: 403 for a refused address, 408 for a timeout, 415 for a type fcb can't read. They were all 502.
- A second URL for `crawl` or `map` is an error, and a flag that does nothing for a command gets a warning.
- Nothing goes to Firecrawl Cloud that names an address on your machine or network, wherever in the request it stands. fcb also refuses to send what it can't check, such as a body that isn't UTF-8.
- The binary has grown from 3.4 to 8.7 MB on macOS and from 3.7 to 9.6 MB on Linux. HTML pages take about 4% more CPU each than in 0.3.3 ([numbers](BENCHMARKS.md#040-next-to-033)).

## 0.3.3

**Fixed**

- A page that names a charset with a character outside ASCII, as in `<meta charset=é>`, no longer ends the program. One such page stopped a whole crawl, or `fcb serve` with everything it was doing.

## 0.3.2

**Fixed**

- Every named entity is decoded, so `&eacute;` comes out as é. fcb knew 28 of HTML 4's 252.
- A page that leaves out its `</head>`, as HTML allows, is read instead of coming out empty.
- `crawl` no longer stops for seconds at a time when a DNS reply goes missing. It looked the site's address up for every page; now it asks once a minute at most.

**Changed**

- Built with Blood 0.0.25.

## 0.3.1

Every issue reported against 0.3.0 is fixed. Thank you to everyone who sent one, and to the people who sent code.

**Fixed**

- Sites that answer 404 to anyone who accepts Markdown, such as react.dev, now work with `scrape`, `crawl` and `map`. ([#1](https://github.com/kllymx/firecrawl-blood/issues/1), reported by [@Farisarditiyanto](https://github.com/Farisarditiyanto))
- `map` uses the Public Suffix List to tell sites apart, so mapping one github.io site no longer lists another's pages. ([#2](https://github.com/kllymx/firecrawl-blood/issues/2), reported by [@Farisarditiyanto](https://github.com/Farisarditiyanto))
- Pages in Shift_JIS, GBK, windows-1251 and other older charsets come out as text instead of garbage. ([#3](https://github.com/kllymx/firecrawl-blood/issues/3), reported by [@Farisarditiyanto](https://github.com/Farisarditiyanto))
- `crawl` obeys robots.txt rules with wildcards, `$` and query strings, and checks the start page too. ([#5](https://github.com/kllymx/firecrawl-blood/issues/5), reported by [@arditiyanto-rgb](https://github.com/arditiyanto-rgb), fixed by [@popisec22](https://github.com/popisec22) in [#7](https://github.com/kllymx/firecrawl-blood/pull/7))
- `javascript:` and similar links no longer reach the Markdown, however they are spelled, and a crafted address can't end its link early and start another. ([#6](https://github.com/kllymx/firecrawl-blood/issues/6), reported by [@arditiyanto-rgb](https://github.com/arditiyanto-rgb))
- Some sites that 0.3.0 could not read now work, such as apple.com and bing.com. It sent its User-Agent header twice, which some servers refuse, and it rejected some valid replies. Blood 0.0.24 fixes both. A few sites behind Cloudflare, such as medium.com and apnews.com, now refuse fcb when it runs from a server.
- A URL that only your machine or network knows is no longer sent to Firecrawl Cloud when it fails locally. A company host name that doesn't resolve at that moment still is.
- Endless redirects stop after 10. A damaged gzip body is an error instead of garbage. Huge `--limit` values no longer crash, and control characters stay out of crawl listings and file headers. ([#7](https://github.com/kllymx/firecrawl-blood/pull/7) by [@popisec22](https://github.com/popisec22))

**Changed**

- Built with Blood 0.0.24, which adds IPv6. fcb now builds and runs on Windows, x64 and ARM64. ([#4](https://github.com/kllymx/firecrawl-blood/issues/4), worked out by [@WissiW](https://github.com/WissiW) and [@arditiyanto-rgb](https://github.com/arditiyanto-rgb))
- `serve` refuses requests that come from a web page. `--allowed-host NAME` lets one more host name in, for Docker or a proxy.
- `mailto:` links keep their address, as in Firecrawl Local. Links that open apps become plain text.
- A sitemap on another site is read only over https and never from a private address.
- A page that answers with a 4xx is asked for twice, so a crawl of a site with dead links takes a little longer.
- A flag value that isn't a number is an error.
- `blood lint` is clean ([#13](https://github.com/kllymx/firecrawl-blood/pull/13) by [@seniordevbot](https://github.com/seniordevbot)), and CI tests Linux, macOS and Windows.

## 0.3.0

First release: `scrape`, `crawl`, `map` and `serve`.
