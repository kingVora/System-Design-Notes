# Web Crawler - Notes

## Problem Statement
Design a Web Crawler. Also known as a robot or spider, it is widely used by search engines to discover new or updated content on the web. It starts by collecting few web pages and then follows links on those pages to collect new content.

## Use Cases
- Search engine indexing.
- Web archiving.
- Web mining.
- Web monitoring.

## Assumptions
- Assume 1 billion web pages are downloaded every month.
- QPS: 1,000,000,000 / 30 days / 24 hrs / 3600 ~ 400 pages per sec.
- Peak QPS = 2*QPS = 800
- Assume the avg web page size is 500k.
- 1 billion * 500k = 500 TB storage per month.
- Data to be stored for five years, 500TB * 12 * 5 = 30PB


## High level architecture
### Components Overview: 

---

### 1. **Seed URLs**
- Starting point for the crawl process.  
- Can be categorized by **topic** (e.g., healthcare, sports) or **locality**.

---

### 2. **URL Frontier**
- Acts as a **queue** holding URLs to be downloaded.  
- Ensures **politeness**, **prioritization**, and **freshness**.

---

### 3. **HTML Downloader**
- Downloads pages from URLs.  
- Follows `robots.txt` (Robot Exclusion Protocol).  

**Optimizations:**
- Distributed crawlers  
- Cached DNS lookups  
- Geographic distribution for lower latency  
- Timeout handling  

---

### 4. **DNS Resolver**
- Resolves hostnames to IP addresses for the downloader.  
- DNS responses should be **cached** to minimize lookups.  

---

### 5. **Content Parser**
- Parses downloaded HTML pages.  
- Validates structure and removes malformed content.  
- Detects and filters duplicates via hashing or checksums.  

---

### 6. **Content Seen**
- Checks if a page’s content already exists in storage.  
  - ✅ If new → Pass to **Link Extractor**  
  - ❌ If duplicate → Discard  

---

### 7. **Link Extractor**
- Extracts all hyperlinks from an HTML page.  
- Sends discovered URLs to **URL Filter**.  

---

### 8. **URL Filter**
- Filters out:  
  - Blacklisted domains  
  - Invalid or malformed URLs  
  - Non-HTTP(S) links  

---

### 9. **URL Seen**
- Checks whether the URL has already been processed.  
- Uses **URL Storage** to track visited URLs.  

---

### 10. **URL Storage**
- Persists all visited URLs.  
- Enables deduplication and crawl resumption.

---

## ⚙️ Workflow Summary

1. Add seed URLs to the **URL Frontier**.  
2. **HTML Downloader** fetches a batch of URLs.  
3. Downloader queries **DNS Resolver** → gets IP → downloads pages.  
4. **Content Parser** validates pages → passes to **Content Seen**.  
5. **Content Seen** checks duplicates.  
6. **Link Extractor** finds new URLs → **URL Filter** cleans them.  
7. **URL Seen** checks against **URL Storage**.  
8. New URLs are pushed back into the **URL Frontier**.  

---

## 🔍 Design Deep Dive

### 1. **DFS vs BFS**
- **DFS** → can go too deep; risk of missing breadth.  
- **BFS** → preferred for wide exploration, but lacks prioritization.  
➡️ Hence, **URL Frontier** manages both **order and priority**.

---

### 2. **URL Frontier Mechanics**

#### 🧭 Politeness
- Avoid overwhelming servers with too many requests.  
- Download **one page at a time per host**, with a delay between requests.  
- Each host has a **separate queue**.  
- A **queue selector** assigns queues to worker threads.

#### 🥇 Priority
- Focus on **quality over quantity**.  
- Prioritize based on:  
  - PageRank  
  - Site traffic  
  - Update frequency  
- **Front queue** manages priority.  
- **Back queue** manages politeness.

#### ♻️ Freshness
- Re-crawl pages periodically based on:  
  - Historical update rate  
  - Importance (e.g., homepage vs deep link)

#### 💾 Storage
- Store most URLs on disk.  
- Use **data buffers** to batch read/write operations for efficiency.

---

### 3. **HTML Downloader (Advanced)**
- Respect `robots.txt` to stay compliant.  
- Retry failed downloads with exponential backoff.  
- Maintain per-host concurrency limits.

---

### 4. **Robustness**
- Periodically save crawler states (so you can resume).  
- Handle network failures gracefully.  
- Validate data before ingestion.

---

### 5. **Extensibility**
- Modular design for easy plug-ins:  
  - Link extractor → image/video downloader  
  - Web monitor → analytics collector  

---

## 🚫 Detecting & Avoiding Problematic Content

- **Duplicate content:** Use content hashing (MD5/SHA).  
- **Spider traps:** Avoid infinitely deep links (set max URL depth).  
- **Data noise:** Filter out ads, scripts, or irrelevant snippets.  

---

## 🧠 Wrap-Up & Best Practices

### 🌐 Server-Side Rendering
- Render JavaScript-heavy pages to discover dynamically generated links.

### 🧹 Content Filtering
- Include an **anti-spam** component to discard low-quality or irrelevant pages.

### ⚡ Scaling & Reliability
- **Horizontally scale** crawler instances.  
- **Replicate and shard** databases.  
- Ensure **availability**, **consistency**, and **fault tolerance**.  
- Include **analytics** for monitoring performance and coverage.

---

✅ **In Summary:**  
A scalable, polite, and modular web crawler ensures:
- Efficient URL management  
- Intelligent prioritization  
- Fresh and clean data collection  
- Fault-tolerant, extensible architecture  
