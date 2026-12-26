# blood-seo-crawler

An open-source marketing primitive written in [Blood](https://github.com/anomalyco/blood): one small binary that crawls a website and reports the SEO basics.

Give it a starting URL. It crawls the pages on that host and reports:

- each page's status code, title, meta description and canonical URL, and whether the title or description is missing
- broken links (4xx, 5xx, or requests that failed) and the pages that link to them, including links to other hosts
- whether `/sitemap.xml` exists, and which URLs listed in it do not answer 2xx

It prints a readable report, or JSON with `--json`. It has no accounts, no hosted service, no analytics and no tracking. It only sends requests to the site you point it at and the links that site makes.

> [!WARNING]
> **Blood is early pre-alpha.** Its language and libraries change without backward compatibility before 1.0, and its TLS and cryptography are unaudited. This project was built and tested with **Blood 0.0.23** (`blood 0.0.23 (#304e45c1)`). `package.blood` pins that compiler version and `package.lock` pins its libraries to Blood's `v0.0.23` tag, so moving to a newer Blood may need code changes.

## Build

You need Linux x86-64 (glibc 2.27+, a Haswell/Zen or newer CPU) or macOS 15+ on Apple Silicon, and Clang 16 or newer. See [Blood's platform table](https://github.com/anomalyco/blood#get-started) for the details.

```sh
# Install Blood
curl -fsSLO https://github.com/anomalyco/blood/raw/HEAD/tools/install/install.sh
sh install.sh
export PATH="$HOME/.blood/bin:$PATH"

# Build
git clone https://github.com/coreyhaines31/blood-seo-crawler
cd blood-seo-crawler
blood build
```

`blood build` writes the `seo_crawler` binary in the project directory. If your installed Blood is not 0.0.23, `blood` offers to download the pinned version (or run `blood toolchain install 0.0.23` first). On Debian or Ubuntu, `sudo apt-get install clang` gets a new enough Clang.

## Run

```sh
./seo_crawler https://example.com/
./seo_crawler --max-pages 500 https://example.com/
./seo_crawler --json example.com > report.json
```

| Option | Default | What it does |
|---|---|---|
| `<URL>` | | Where to start. Without a scheme, `https://` is assumed. Only pages on this host (and port) are crawled. |
| `--max-pages N` | 100 | Stop after fetching this many pages on the host. |
| `--json` | off | Print the report as JSON instead of text. |
| `--no-external` | off | Do not request links to other hosts. |
| `--max-sitemap-urls N` | 500 | Check at most this many URLs from the sitemap. |
| `--timeout-ms N` | 10000 | Time limit for each phase of a request (connect, headers, body). |

The exit status is 0 when nothing is broken, 1 when a crawled page, a link or a sitemap URL fails, and 2 for bad arguments, so the crawler can gate a CI job.

A text report looks like this:

```text
SEO crawl of http://localhost:8765/
Crawled 3 page(s), limit 100.

PAGES
  200  http://localhost:8765/
       title: Demo site
       description: A demo
  200  http://localhost:8765/about.html
       title: About
       description: MISSING
  404  http://localhost:8765/nope.html

BROKEN LINKS (2)
  404  http://localhost:8765/nope.html
       linked from: http://localhost:8765/
  ERR  http://127.0.0.1:9/
       error: GET http://127.0.0.1:9/: connect: 127.0.0.1:9: Connection refused
       linked from: http://localhost:8765/

SITEMAP
  http://localhost:8765/sitemap.xml: 2 URL(s) listed, 2 checked, 1 failing
  404  http://localhost:8765/gone.html

SUMMARY
  pages crawled:        3
  missing title:        0
  missing description:  1
  broken links:         2
  failing sitemap URLs: 1
```

The JSON report has the same content: `pages`, `broken_links` (each with `found_on`), `not_crawled`, `external_links` and `sitemap`.

## How it decides

- **Same host** means the same host name and port. `http://` and `https://` on the same host count as one site; `www.example.com` and `example.com` do not.
- **Pages are crawled breadth-first**, one request at a time, starting from the URL you give. `#fragments` are dropped, and `mailto:`, `tel:` and `javascript:` links are skipped.
- **Redirects are followed, not reported as broken.** A page that answers 301 is listed with its target, and the target is crawled or checked like any other link. A redirect with no `Location` is broken.
- **Links to other hosts** are checked with `HEAD`, falling back to `GET` when the server refuses `HEAD`.
- **Sitemap URLs must answer 2xx.** A sitemap URL that redirects is listed as failing, because sitemaps should list final URLs. A sitemap index is followed one level down (up to 20 child sitemaps).
- **Pages over 5 MiB** and requests that time out are reported as failed.
- **Plain HTTP and private addresses are allowed**, so you can crawl `localhost` and staging servers.

It does not run JavaScript, read `robots.txt`, or check images, scripts and stylesheets. Links are read from `<a href>` only.

## Test

```sh
blood test
```

The crawl tests start a real HTTP server on a loopback port, serve a small fixture site (good pages, a missing page, a 500, a redirect and a sitemap), and crawl it. They never touch the public internet. Other tests cover HTML extraction, URL resolution, sitemap parsing and the report formats.

Before a commit, also run `blood check` and `blood lint`.

## Layout

| File | What it holds |
|---|---|
| `main.blood` | Command-line arguments and the program entry |
| `crawl.blood` | The crawl, link checks and sitemap checks |
| `extract.blood` | Reading title, description, canonical and links from HTML |
| `sitemap.blood` | Reading `<loc>` values from sitemap XML |
| `urls.blood` | Resolving links and comparing hosts |
| `report.blood` | The text and JSON reports and the exit status |

Each file has its tests next to it in `*_tests.blood`.

## License

MIT. See [LICENSE](LICENSE).
