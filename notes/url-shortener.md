# URL Shortener - Notes

## Problem Statement
Design a URL shortener.

## Assumptions
- 100 million URLs are generated per day.
- Write operation per second = 100,000,000/24/3600 = 1160
- Read operations, assuming it to be in the ratio of 10:1 to write operations,
- Read operations per second: 1160 * 10 = 11,600.
- Assuming the URL shortener service will run for 10 years: 365 * 100,000,000 * 10 = 365 billion records
- Average length of a tiny url: 100 bytes.
- Storage requirements: 365 billion * 100 = 365 TB.


## High level architecture
A) API Endpoints:
    1) Url Shortener endpoint. Eg: POST api/v1/data/shorten
    2) Url Redirection. Eg: GET api/v1/shortUrl

B) URL redirecting
    1) 301 redirect: A permanent map of the shortUrl with the longUrl. Subsequent requests are directly redirected to the longUrl.
    2) 302 redirect: Temporarily moved to the long url, subsequent requests will be sent to url shortening service.

C) URL shortening
    1) Make use of a hash function to map the long url to a hash which will be appended to the shortened url.

## Design Deep Dive
A) Data model: A normal rdbms table. (Efficient storage, cheaper memory usage).

B) Hash function: 
Length: Possible characters -> [0-9,a-z,A-Z] -> 10+26+26 = 62 characters.
        Minimum length: n such that 62^n >= 365 billion
        n = 7. 62^7 = 3.5 trillion around
### Key Generation (Hash Functions)
1) **Hash + Collision Resolution**
   - Pros: Simple, unpredictable URLs
   - Cons: Collision possible, DB query overhead
2) **Base62 Conversion of Unique ID**
   - When we get a new longURL, get a unique ID for it and Base62 convert it.
   - Pros: Collision-free, simple to implement
   - Cons: URL length grows, predictable sequence

## Wrap Up
   - Can talk about rate limiting.
   - Can talk about analytics. 

### Trade-offs
- RDBMS vs NoSQL for scale  
- Hash vs Base62 (collision vs predictability)


