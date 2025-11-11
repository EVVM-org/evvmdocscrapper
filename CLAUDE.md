# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

EVVM Documentation Scraper - Automated web scraper that converts EVVM blockchain documentation into LLM-friendly llms.txt format following the [llmstxt.org](https://llmstxt.org/) specification.

**Key Purpose**: Crawl https://www.evvm.info/docs/, extract clean markdown content, and generate two files:
- `dist/llms.txt` - Minimal index file (1.1KB) with key links
- `dist/llms-full.txt` - Complete documentation (753KB, ~150 pages) including EIP-191 standard

## Development Commands

### Running the scraper
```bash
# Smart scrape (recommended) - checks for changes before scraping
npm run scrape

# Force scrape - bypass change detection
npm run scrape -- --force

# Interactive menu with all options
./scrape.sh

# Update only EIP-191 content in existing llms-full.txt
npm run add-eip191
```

### Building
```bash
# Compile TypeScript to JavaScript
npm run build

# Run compiled JavaScript
npm start
```

### Installing dependencies
```bash
npm install
```

## Architecture

### Core Components

**build-llms-full.ts** (Main scraper)
- Entry point that orchestrates the entire scraping process
- Uses Crawlee's CheerioCrawler to crawl EVVM docs starting from `/docs/intro`
- Extracts clean content using `extractPageMarkdown()` which removes navigation, breadcrumbs, emojis
- Converts HTML to markdown using Turndown service
- Sorts pages using PAGE_ORDER array (docs menu structure, not alphabetical)
- Scrapes EIP-191 separately and strategically inserts it after "Process of a Transaction" section
- Generates metadata comment header with timestamp, page count, hash, and version
- Creates both `llms.txt` (index) and `llms-full.txt` (full docs)
- Integrates with change-detector.ts for smart scraping

**change-detector.ts** (Smart change detection)
- Implements lightweight fingerprinting to avoid unnecessary scrapes
- `getWebsiteFingerprint()` - Quickly crawls site to get list of page URLs (~5-10 seconds)
- Generates SHA-256 hash of sorted page URLs for comparison
- `extractMetadataFromFile()` - Reads metadata comment from previous scrape
- `hasWebsiteChanged()` - Compares old vs new page count and hash
- Returns detailed change detection result with reason
- Enables 95% time savings when docs haven't changed

**add-eip191.ts** (Standalone EIP-191 updater)
- Scrapes EIP-191 standard from https://eips.ethereum.org/EIPS/eip-191
- Inserts content into existing llms-full.txt between "Process of a Transaction" and "EVVM Core Contract" sections
- Uses same `extractPageMarkdown()` function for consistency
- Useful for updating EIP-191 without re-scraping entire site

**page-order.ts** (Documentation structure)
- Exports `PAGE_ORDER` array defining logical documentation order (149 entries)
- Follows EVVM docs menu hierarchy: Intro → QuickStart → Core Contract → Staking → Name Service → Treasury → Signatures → Registry → NPM Libraries
- `getPageOrderComparator()` - Returns sort function that respects this order
- Pages not in order list fall back to alphabetical sorting

### Key Technical Details

**Content Extraction Logic** (extractPageMarkdown function)
- Targets `<article>`, `<main>`, `.theme-doc-markdown` containers
- Removes navigation, breadcrumbs, pagination elements
- Strips emojis and emoji variation selectors from titles and headings
- Skips duplicate H1 titles and "X items" metadata
- Filters out navigation lists (short items with only links)
- Preserves headings, paragraphs, lists, code blocks, tables, blockquotes
- Converts HTML to markdown while preserving code fence formatting

**EIP-191 Strategic Placement**
- EIP-191 (Ethereum Signed Data Standard) is critical for understanding EVVM signatures
- Inserted after "Process of a Transaction in EVVM" section (index position after processOfTransactionIndex)
- Falls back to appending at end if insertion point not found
- Metadata tracks `eip191Included: true` to indicate presence

**Metadata Format** (embedded in llms-full.txt header)
```typescript
{
  timestamp: string;      // ISO 8601 format
  pageCount: number;      // Number of EVVM pages (not including EIP-191)
  pagesHash: string;      // First 16 chars of SHA-256 hash of sorted URLs
  eip191Included: boolean;
  version: string;        // Currently "2.0.0"
}
```

**Crawlee Configuration**
- maxConcurrency: 5 for main scraper, 3 for fingerprinting, 1 for EIP-191
- Respects rate limits and robots.txt (handled by Crawlee)
- Only crawls URLs starting with `${DOMAIN}/docs/`
- Request timeout: 60 seconds

### Important Constants (src/build-llms-full.ts)
```typescript
const DOMAIN = 'https://www.evvm.info';
const START_URL = `${DOMAIN}/docs/intro`;
const DOCS_PREFIX = `${DOMAIN}/docs/`;
const EIP_191_URL = 'https://eips.ethereum.org/EIPS/eip-191';
```

## Technology Stack

- **TypeScript** (5.9) - Type-safe Node.js development
- **Crawlee** (3.15) - Web crawling framework with CheerioCrawler
- **Cheerio** (1.1) - Fast, flexible HTML parsing
- **Turndown** (7.2) - HTML to Markdown converter
- **tsx** (4.20) - TypeScript execution without compilation

## Important Implementation Notes

### When modifying scrapers
- Always test that metadata comment is generated correctly (affects change detection)
- Verify EIP-191 insertion point logic if changing section detection
- Update PAGE_ORDER array when EVVM docs structure changes
- Maintain consistent `extractPageMarkdown()` across all scrapers

### Change detection system
- Fingerprint does NOT include EIP-191 (only EVVM docs pages)
- Metadata tracks EIP-191 separately with `eip191Included` boolean
- Force flag (`--force`) bypasses all change detection
- Crawlee uses temporary queues with timestamps to avoid stale data

### llms.txt compliance
- Follows specification at https://llmstxt.org/
- Index file (llms.txt) points to full context file (llms-full.txt)
- Each section includes permalink for attribution
- Header format: H1 title → intro paragraph → sections with H2s

### Terminal UI
- Uses ANSI color codes for output formatting
- ASCII art banners for visual appeal (see showBanner functions)
- Progress indicators show scraping status in real-time
