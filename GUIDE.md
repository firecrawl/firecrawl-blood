# fcb guide

[Overview and downloads](README.md) · [Commands](#use) · [API](#the-api) · [AI agents](#ai-agents) · [Firecrawl Cloud](#firecrawl-cloud) · [Safety](#safety) · [Limits](#limits) · [Source build](#build-from-source)

## Use

Start with public URLs. Set `FIRECRAWL_CLOUD=off` if you want to keep everything on this machine.

```sh
./fcb scrape https://example.com                 # Firecrawl JSON: {"success":true,"data":{"markdown":...,"metadata":{...}}}
./fcb scrape https://example.com --markdown      # just the Markdown
./fcb scrape https://example.com https://example.org   # several pages, side by side: a JSON array of envelopes
./fcb scrape https://example.com --format markdown,html,rawHtml,links
./fcb scrape https://example.com --include-tags '.price, table' --exclude-tags nav
./fcb scrape https://example.com --header 'Accept-Language: de' --timeout 10000

./fcb crawl https://docs.firecrawl.dev/ --limit 100 --out docs   # one Markdown file per page, an index on stdout
./fcb crawl https://docs.firecrawl.dev/ --limit 100 --out docs --resume   # goes on where that one stopped
./fcb crawl https://docs.firecrawl.dev/ --include '^/api-reference/' --exclude '/v1/'
./fcb crawl https://example.com --max-depth 2 --entire-domain --delay 0.5
./fcb map https://docs.firecrawl.dev/ --search scrape --limit 50  # {"success":true,"links":[...]}

./fcb serve --port 3002                          # the Firecrawl API on 127.0.0.1

./fcb search "blood programming language"        # web search on Firecrawl Cloud (no account needed)
./fcb login                                      # sign in once in your browser for Alexandria and account tools
./fcb find-tools "company filings"               # find Alexandria data providers
./fcb data fred series/observations --options '{"series_id":"CPIAUCSL"}'
```

`fcb help` lists every flag. Sites see a browser's User-Agent that ends in `FirecrawlBlood/0.7.0`; `--user-agent` or `FIRECRAWL_LOCAL_USER_AGENT` sets another. A flag that does nothing for a command gets a warning. `--browser` is there so that Local's command lines work; `always` gets a warning too, since fcb has no browser. fcb exits with 0 when all went well, 1 when something failed and 2 when the command line makes no sense.

**Pages.** By default a scrape leaves out navigation, headers, footers, cookie banners and the like. `--full-page` keeps them. `--include-tags` and `--exclude-tags` take CSS selectors: the first keeps only what they match, the second drops it. `html` is the cleaned page, `rawHtml` the page as it came, and `rawBase64` its bytes, for files of any type. Links to a place on the same page, such as footnotes and tables of contents, keep their whole address. `--no-same-page-links` leaves their text only, which makes shorter Markdown. The metadata has the title, description, language, icon, author, canonical address, headings, JSON-LD and every meta tag of the page, under Firecrawl's names.

**PDFs** come back as Markdown with their headings, lists, tables, links and columns in reading order. fcb has no OCR, so it can't read a scan. When no page has text, `scrape` and `serve` ask [Firecrawl Cloud](#firecrawl-cloud) for the file, unless the Cloud is off or the address is private. Local doesn't do that. If the Cloud can't read it either, you get empty Markdown and a warning. When only some pages are scans, the rest is read here, nothing is sent, and the warning says which text is missing. A PDF that opens without a password is read, whatever its owner has locked.

**Office files** come back as Markdown too: DOCX, PPTX, XLSX, XLSB, DOC, PPT, XLS, ODT, ODS, ODP, RTF and EPUB. For these and for PDFs it doesn't matter what type the site gives them. AI agents can also read files on this machine, through `fcb mcp`. A document may unpack to 128 MiB and become 32 MiB of Markdown. Beyond that it is cut short with a warning, or refused. So is one that is damaged or needs a password. fcb converts as many at once as the machine has cores, and the others wait their turn within their `--timeout`.

**Crawls** follow links from the first page, below its path unless you say `--entire-domain`, and read the site's sitemaps, unless you say `--no-sitemap`. `--concurrency` (8, at most 64) pages are fetched side by side. `--include` and `--exclude` are regular expressions for the path, can be repeated, and need no `^` to match in the middle. Look-around and back-references (`(?=x)`, `\1`) aren't supported. The first page is always read. Links that end in `.pdf`, `.docx`, `.zip` and other endings of files are not followed, as in Local. Scrape those by their address. `--out` writes `0001-docs.firecrawl.dev_page.md` files with `url` and `title` front matter, the same names Local uses, and lists the pages that failed. A page that is probably not whole, for instance because it needs JavaScript, has a `warning` there too. The crawl names these pages when it ends, 50 at most, and counts them in its last line. Without it, you get one JSON document with every page.

**A crawl that was stopped.** With `--out`, each page is saved soon after it came, so what a crawl had is there when it is stopped or killed. The same command with `--resume` fetches the rest: pages that are in the folder stay as they are, those that failed or whose file is gone are tried again, and the sitemaps are read again. It needs the same address and the same options that choose pages or parts of them, such as `--include`, `--max-depth` or `--full-page`; with others it stops and says which. `--limit`, `--concurrency`, `--delay` and `--timeout` may change, so a higher `--limit` also extends a crawl that is complete. Give each `--header` again, because fcb doesn't write them down. Without `--resume` a crawl starts over.

What a crawl knows is in a hidden file in the folder, such as `.fcb-crawl-docs.firecrawl.dev.jsonl`. Windows shows it like any other. It stays there when the crawl is complete, and you can delete it if you won't go on with that crawl. It has the addresses, titles and warnings of pages, and none of your headers. While a crawl runs, a page may still get another number, because the numbers follow the order in which pages were found and leave out those that failed. The numbers are final when it ends, or change once more when `--resume` finds a page that had failed. A crawl that can't write a page, for instance because the disk is full, ends there with an error. Two crawls of one site can't share a folder at the same time: the second one saves its pages at its end, with a warning. Crawls of different sites can.

**A site's own pace.** robots.txt is obeyed unless you pass `--ignore-robots`. If it asks for a pause between pages, fcb keeps it, fetches one page at a time and says so. `--delay SECONDS` sets another pause.

A site that answers 429 or 503 with a `Retry-After` gets its pause as well: `crawl` and `map` fetch nothing from it until the time is over, say so, and then ask for the same page again. All pauses of a crawl together come to 30 seconds at most. If the site wants more than that, its pages are errors, and after three such answers in a row the rest is not even asked for. One page is asked for again five times at most. Single and batch scrapes don't wait.

`map` lists subdomains too, and takes `--include`, `--exclude` and `--no-sitemap` as `crawl` does. `--search TEXT` keeps the addresses that contain it. The [Public Suffix List](https://publicsuffix.org/) decides where a site ends, as in Local: `docs.example.co.uk` belongs to `example.co.uk`, but `someone.github.io` and `another.github.io` are separate sites.

**Large sitemaps.** fcb stops reading sitemaps once they have given a few times as many addresses as `--limit` allows: twice as many for `map`, four times for `crawl`. With `--search`, `--include` or `--exclude`, only the addresses that these keep count, so it looks further: at up to 50 sitemaps and 50,000 addresses in each, for ten seconds more at most. `map` tells you when it stopped there and found fewer links than `--limit`.

## The API

`fcb serve` answers the Firecrawl SDKs, unchanged:

```python
from firecrawl import Firecrawl
fc = Firecrawl(api_key="fc-local", api_url="http://127.0.0.1:3002")
print(fc.scrape("https://example.com/").markdown[:200])
print(len(fc.crawl("https://docs.firecrawl.dev/", limit=20).data))
```

| Route | What it does |
|---|---|
| `POST /v2/scrape` (also `/v1/scrape`) | One page |
| `POST /v2/crawl`, `POST /v2/batch/scrape` | Start a job and answer with its id |
| `GET /v2/crawl/{id}`, `GET /v2/batch/scrape/{id}` | Its status and pages. `next` leads to the rest of a large result |
| `GET .../{id}/errors`, `DELETE .../{id}` | What failed; stop it |
| `GET /v2/crawl/active` | Crawls that are running |
| `POST /v2/map` | The addresses of a site |
| `GET /health` | `{"status":"ok"}` |
| Everything else under `/v2` | Goes to [Firecrawl Cloud](#firecrawl-cloud), or answers 501 when that is off |

Jobs live in memory, for an hour after they were last asked about, and end with the server. Up to 32 requests are worked on at once.

`"samePageLinks": false` in a scrape, or in the `scrapeOptions` of a crawl, does what `--no-same-page-links` does. Firecrawl's API doesn't have this option, so a page that comes from the Cloud keeps those links.

Errors are `{"success":false,"code":"...","error":"..."}` with Firecrawl Local's codes. What fcb can't do is never ignored in silence: `waitFor`, `actions`, `mobile`, screenshots, `json`, `summary` and other options and formats it doesn't know are named in `warning`. A crawl's `delay` is in seconds, as in Firecrawl's API, from 0 to 60.

**Other machines.** `--host 0.0.0.0 --token SECRET` lets them in; every request then needs `Authorization: Bearer SECRET`, which the SDKs send as `api_key`. Without a token, fcb refuses to start on an address that others can reach. The token can come from `FIRECRAWL_LOCAL_TOKEN`, which keeps it out of the process list. There is no TLS, so put a reverse proxy in front on a network you don't trust, and tell fcb its name with `--allowed-host`.

## AI agents

`fcb init` gives Firecrawl's tools to the AI tools on your machine: Claude Code, Claude Desktop, Cursor, Windsurf, Gemini CLI and Codex. No Node.js, no port.

```sh
fcb init --dry-run          # says what would change
fcb init                    # adds the server to every tool it finds
fcb init --agent codex      # only this one
fcb init --public-only      # the tools can't read this machine or its network
```

Each tool's settings file gets an entry `firecrawl` that runs `fcb mcp`. Everything else in the file stays as it was, comments included, and the old file is kept beside it as `.firecrawl-bak`. Your API key is never written: Gemini CLI and Codex are told the variable's name, and Claude Code passes it on by itself. Claude Desktop, Cursor and Windsurf may not see your shell's variables. `fcb init` says so when one is set.

`fcb mcp` is the server itself, on stdin and stdout, with the names, inputs and answers of [firecrawl-mcp](https://github.com/firecrawl/firecrawl-mcp-server) 3.47.0.

| Tools | Where they run |
|---|---|
| `firecrawl_scrape`, `firecrawl_map`, `firecrawl_crawl`, `firecrawl_check_crawl_status`, `firecrawl_parse`, `firecrawl_batch_*` with `scrape` | On this machine |
| `firecrawl_search` | Firecrawl Cloud (works keyless or signed in) |
| Alexandria and account tools: `alexandria_library_search`, `alexandria_library_read`, `people_company_search`, `people_company_enrich`, `jobs_search`, `shopping_search`, `firecrawl_research_*`, `firecrawl_developer_search`, `firecrawl_gov_search`, `firecrawl_interact`, `firecrawl_monitor_*` | Firecrawl Cloud, listed once signed in with `fcb login` or when `FIRECRAWL_API_KEY` is set |

With `FIRECRAWL_CLOUD=off` only the first row is listed. With `FIRECRAWL_CLOUD=search` only local tools and `firecrawl_search` are listed. Restart your AI tool after running `fcb login` so `fcb mcp` picks up the Alexandria and account tools. A call that names a private address is never sent to the Cloud.

An answer has at most 40,000 characters, because agents cut longer ones or put them in a file. A longer page, crawl or map comes in parts: the answer says what is missing and which call reads on. `--max-chars N` changes the limit, and 0 removes it. Crawls and batches end with the session. Batch exports (JSON, JSONL, CSV, TSV, Markdown, XLSX, ZIP) are files in your temporary folder.

## Firecrawl Cloud

Some things need Firecrawl's service because a laptop does not have the search index, the network, or the data providers. fcb uses Firecrawl Cloud like Local does:

- **Web search** runs on Firecrawl Cloud: `fcb search "query"`, `POST /v2/search` through `fcb serve`, and `firecrawl_search` in `fcb mcp`. Keyless search works out of the box within rate limits.
- **A page this machine can't get** is retried there by `scrape` and `serve`: after a connection failure, a bot check, a file that fcb can't read, or a PDF with no text on any page. The result says `"source": "firecrawl-cloud"`. With an account, Firecrawl charges [a credit for each page of a PDF](https://docs.firecrawl.dev/features/scrape). `crawl`, batch scrapes and `map` never ask the Cloud.
- **[Alexandria](https://alexandria.firecrawl.dev/) data providers** run on Firecrawl Cloud for structured records (company filings, people and company data, jobs, court records, research papers, and more). Use `fcb find-tools "query"` to discover providers, `fcb data PROVIDER CAPABILITY --options '{...}'` to run one, or `alexandria_library_search` / `alexandria_library_read` through `fcb mcp`. Running providers needs a free Firecrawl account via `fcb login` (or `FIRECRAWL_API_KEY`).
- **The rest of the API**, such as `/v2/search` and `/v2/parse`, is passed on by `serve`.

| Feature | Runs on Firecrawl Cloud | Account needed |
|---|---|---|
| Search (`fcb search`, `/v2/search`, `firecrawl_search`) | Yes | No, keyless search is rate limited |
| Blocked-page & scanned-PDF fallback (`scrape`, `serve`) | Yes | No |
| Alexandria data providers (`fcb find-tools`, `fcb data`, MCP) | Yes | Yes, a free account via `fcb login` |

| Variable | Effect |
|---|---|
| `FIRECRAWL_CLOUD=auto` (default) | Search, fallback retries, and Alexandria all work. |
| `FIRECRAWL_CLOUD=search` | Only web search goes to Firecrawl Cloud. |
| `FIRECRAWL_CLOUD=off` | Nothing goes to Firecrawl Cloud. |
| `FIRECRAWL_API_KEY` | Your account's key (overrides any saved `fcb login`). Without one you get keyless search and retries within Firecrawl's limits. |
| `FIRECRAWL_API_URL` | Another endpoint than `https://api.firecrawl.dev`. Use only one you trust. |

Unset, `FIRECRAWL_CLOUD` means `auto`, as in Local. A value that fcb doesn't know turns the Cloud off.

`fcb login` signs you in with your browser and saves the key in the same place as the Firecrawl CLI and official Rust `firecrawl-local`. fcb uses a login that is already there, and sends its key only to the API that gave it. A running `fcb serve` picks up a new login immediately; restart your AI tool to load Alexandria tools in `fcb mcp`.

A retry sends the full address (with its query), the formats and tags you asked for, the fcb version and your key. Your own request headers stay here. Don't use signed links, credentials or private data, or set `FIRECRAWL_CLOUD=off` before you start.

**What never goes there:** a request that names an address only your machine or network knows, wherever in it that stands. That is a private, loopback or link-local address, a name that leads to one, a name without a dot, an ending such as `.local`, `.internal` or `.lan`, and a `file:` address. What fcb can't read, such as a body that isn't UTF-8 or a request that names more than 200 sites, doesn't go either. Files you upload are not searched. A company host name can still be sent when it doesn't resolve because your VPN is off, or has a public address. Set `FIRECRAWL_CLOUD=off` if that matters.

## Safety

- Cloud metadata and link-local addresses (169.254.0.0/16, 100.100.100.200, fe80::/10, and their IPv4-mapped forms) are always refused, after DNS resolution.
- `serve` listens on 127.0.0.1 unless you say otherwise, and [asks for a token](#the-api) when others can reach it. It refuses localhost and private network targets unless you pass `--allow-private` or set `FIRECRAWL_LOCAL_ALLOW_PRIVATE=1`, and requests that come from a web page: an `Origin` or `Host` that is not this machine gets a 403. `--allowed-host NAME` (repeatable) accepts one more name, for a container that calls `host.docker.internal` or a reverse proxy that passes its own `Host`.
- An address with a login in it, such as `https://user:password@example.com`, is refused. Give the login as a header instead: `--header 'Authorization: Basic ...'`. When a page links to such an address, a crawl leaves the login out.
- Headers you give with `--header`, or as `headers` in the API, go only to the site you named: the same scheme, host and port, or https in place of http. When a redirect or a crawled link leads to another site, `www.` or a subdomain included, only `Accept`, `Accept-Language`, `Cache-Control`, `DNT`, `Pragma` and `User-Agent` go along, and a warning names the ones that stayed behind.
- On the command line, `scrape`, `crawl`, `map` and `mcp` can reach your LAN, as Local's do. `--public-only` turns that off.
- **Markdown from a page is still untrusted.** The links fcb writes lead only to `http`, `https`, `mailto` and `tel` addresses, its images only to `http` and `https`, and neither an address nor brackets in a link's text can end the link early. Text that would read as a heading, a link or an HTML tag is escaped, but emphasis such as `*this*` is not, and pages served as plain text or Markdown come through as written. Sanitize it before you render it.
- A sitemap on another site, such as a CDN, is read only over https and never from a private address, whoever names it: robots.txt, a redirect or a sitemap index. The pages it lists are crawled only if they are on the site you asked for.
- **Certificates on macOS** are checked against Mozilla's CA list, compiled in as of Dec 3, 2026 (`roots.blood`). This skips the system Keychain, which is slow to read. If a site's CA is not on that list, fcb tries again with the Keychain. Two things follow: a CA you marked as distrusted in the Keychain is still trusted if Mozilla lists it, and the list only changes when fcb is rebuilt. `FCB_KEYCHAIN=1` uses only the Keychain. The fallback has a unit test with a stand-in, not a test against a real Keychain-only CA.
- **`SSL_CERT_FILE`** names a PEM file of certificates to trust instead of the system's, on every system. Set it if a proxy on your network signs with a certificate of its own.
- **`--ca-file FILE`**, which can be repeated, and **`FCB_CA_FILE`** add certificates to those instead of replacing them, whether they are the system's or come from `SSL_CERT_FILE`. Use them for an authority of your company's own, or for a site that forgets to send its intermediate certificate: name a PEM file with that intermediate. `FCB_CA_FILE` takes several files, with `:` between them, or `;` on Windows. fcb stops if a file is missing or has no certificate in it. **What you add is trusted for every site, and for Firecrawl Cloud**, so add no more than you need. On macOS it can't be combined with `FCB_KEYCHAIN=1`.

## Limits

- **TLS 1.3 only, unless you pass `--tls12`.** With it, `scrape`, `crawl`, `map`, `serve` and `mcp` read sites that refuse TLS 1.3 over TLS 1.2, with the ciphers that are still considered safe (ECDHE with AES-GCM or ChaCha20). **It is off by default because fcb's TLS 1.2 client is hand-written and has not been audited.** Once it is on, somebody on your network can make any site look as if it refused TLS 1.3, and so have fcb use that client. What goes to Firecrawl Cloud, your API key included, never does. Without the flag, and for anything older than TLS 1.2, the Cloud may help for `scrape` and `serve`.
- **Strict HTTP/1.1 parser.** Some servers' replies are rejected as malformed (`bad reply at byte N`). No HTTP/2 client.
- **No JavaScript rendering.** What a page builds in the browser is missing. fcb warns when a page has little text of its own, and when the page carries MDX source, as many documentation sites do, with sentences that its HTML lacks. In other pages a part can be missing without a warning. An incomplete page isn't retried in the Cloud.
- **PDFs are read by their layout, which can go wrong.** Tables without drawn lines are the weakest part: cells can end up glued together or in the wrong column. Formulas come out line by line, not as LaTeX. Some headings are missed, and some lines become headings that aren't. A small index can land on the wrong line, and tall bars and flat braces are missing. Letters and signs that fcb doesn't know are left out, with a warning from three on a page. A page whose words are drawn as lines or kept as small pictures is left out, also with a warning. A few such words, as in a logo or a title, go missing without one, and so do those on a page with much other text. Page headers and footers can stay in when the page numbers restart or skip. Raised cents stay raised (`$3.²⁹`) when the point is as large as the price, because they could be a footnote.
- **A document made to be slow can hold a core until its `--timeout`.** Other documents wait meanwhile, but pages don't.
- **Old and locked Office files are refused:** Word before 6, PowerPoint before 97, Excel before 5, and anything that needs a password. In PPT files numbered lists come out as bullets.
- **Charsets come from what the page declares:** a byte-order mark, the `Content-Type` header, or a `<meta>` tag near the top, as in browsers. A page that declares nothing is read as UTF-8, with no guessing. `fcb file` reads UTF-8 only.
- **The HTML reader builds a small tree of its own, not the one the WHATWG standard describes.** That is a large part of why it is fast. On badly broken pages it may see something else than a browser does.
- **Pre-alpha everything.** Blood changes weekly, has no package registry, and its TLS has had no audit.

## Build from source

You need Clang 16 or newer (Xcode's command line tools on macOS). From the repository root, download and review the [Blood installer](https://github.com/anomalyco/blood/blob/e81cbcb1b714fe58b5f7105029795fb684385674/tools/install/install.sh) before running it.

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/e81cbcb1b714fe58b5f7105029795fb684385674/tools/install/install.sh
```

```sh
sh install.sh --version 0.0.29          # about 240 MB in ~/.blood
export PATH="$HOME/.blood/bin:$PATH"

blood pkg fetch     # the http, html and regex packages, pinned to v0.0.29 in package.lock
blood test          # ok ... failed=0
blood build         # writes ./fcb (optimized; about 6 s on an M5 Max, 22 s on a 4-core VM)
```

On a pre-Haswell x86-64 CPU, build with `BLOOD_CPU=generic blood build`.

### Windows

Blood calls its own Windows support experimental. Install it with [its Windows notes](https://github.com/anomalyco/blood/blob/e81cbcb1b714fe58b5f7105029795fb684385674/docs/windows-bootstrap.md#install-it), which also list the LLVM and Visual Studio parts it needs. Then, from the repository root:

```powershell
blood pkg fetch
blood test
blood build -o fcb.exe
blood build --target aarch64-pc-windows-msvc -o fcb-arm64.exe   # for ARM64, from the x64 compiler
```

[CI](.github/workflows/test.yml) builds fcb on Windows x64 and ARM64, then scrapes a page over HTTPS and runs the crawl and serve tests with the result. [@WissiW](https://github.com/WissiW) and [@arditiyanto-rgb](https://github.com/arditiyanto-rgb) got it working on their own machines first ([#4](https://github.com/kllymx/firecrawl-blood/issues/4)).

## Layout

| File | What it does |
|---|---|
| `main.blood`, `args.blood` | The commands and their flags |
| `fetch.blood` | Request headers, redirects, gzip, certificate roots, the metadata-address guard |
| `roots_extra.blood` | The certificates that `--ca-file` and `FCB_CA_FILE` add |
| `scrape.blood` | One page: fetch, block detection, Cloud fallback |
| `partial.blood` | Whether a page leaves parts of its text to JavaScript |
| `tree.blood`, `rules.blood`, `clean.blood`, `select.blood` | A page as a tree, what counts as page furniture, the cleaned HTML, CSS selectors |
| `html.blood`, `markdown.blood`, `tables.blood`, `code.blood`, `formula.blood`, `escape.blood`, `links.blood`, `edges.blood` | The tree as Markdown |
| `head.blood` | Metadata |
| `crawl.blood`, `pause.blood` | Runs the crawls and maps that `pkg/api` plans. What a site's `Retry-After` asks for |
| `folder.blood` | The files of `crawl --out`, and the journal that `--resume` goes on from |
| `serve.blood` | The server |
| `cloud.blood`, `private.blood`, `login.blood` | Firecrawl Cloud, what must not go there, and signing in |
| `mcp_host.blood` | `fcb mcp` and `fcb init`: what the MCP package needs from the program |
| `roots.blood` | Mozilla's CA certificates, generated by `tools/mkroots.py` |
| `pkg/api` | The Firecrawl v2 API without any network: requests in, pages to fetch out, replies. robots.txt, sitemaps, filters and jobs are here, and the Public Suffix List, generated by `tools/mksuffixes.py` |
| `pkg/mcp` | The MCP server and `init`. `tools.blood` is generated by `tools/mktools.mjs` from firecrawl-mcp |
| `pkg/tls12` | A TLS 1.2 client without I/O. `older.blood` sends pages over it |
| `pkg/doc` | What a file is, and what a converter for one gives back |
| `pkg/pdf` | PDFs to Markdown. `pkg/pdftool` has its fuzzer, and `tools/mktables.py` there generates `tables.blood` |
| `pkg/office` | Office files to Markdown. `pkg/officetool` has its fuzzer |
| `pkg/charset` | Text from bytes in any charset a page declares, with the WHATWG tables, generated by `tools/mkcharsets.py` |
| `tests/` | Sites, addresses and callers that misbehave, on loopback: `python3 tests/crawl_hostile.py ./fcb`. `crawl_resume.py` kills crawls and goes on with them. `ca_file.py` is about certificates. `fuzz.py` makes up broken pages, API requests and MCP messages |
| `*_tests.blood` | Unit tests |
