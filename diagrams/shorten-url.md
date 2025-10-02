## URL Shortening Deep Dive

```mermaid
flowchart TD
    A[input: LongURL] --> B{longURL in DB?}
    B -->|Yes| C[Return shortURL]
    B -->|No| D[Generate a new ID]-->E[Convert ID to shortURL]-->F[Save ID, shortURL, longURL in DB]
```

## URL Redirecting Deep Dive

```mermaid
flowchart LR
    User([User]) -->|1 GET tinyurl| LB[Load Balancer]
    LB -->|2| WS[Web Servers]
    WS -->|3| Cache[(Cache)]
    WS -->|4| DB[(Database)]
    WS -->|5 Return long URL| User
```