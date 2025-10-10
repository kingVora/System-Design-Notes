# WEB CRAWLER

```mermaid
flowchart LR
    A[Seed URLs] -->|1| B[URL Frontier]
    B -->|2| C[HTML Downloader]
    C -->|3| D[DNS Resolver]
    C -->|4| E[Content Parser]
    E -->|5| F{Content Seen?}
    F -->|6| G[(Content Storage)]
    F -->|7| H[Link Extractor]
    H -->|8| I[URL Filter]
    I -->|9| J{URL Seen?}
    J -->|10| K[(URL Storage)]
    J -->|11| B
```

## POLITENESS AND PRIORITIES

```mermaid
flowchart TD
    A[input URLs] --> B[Prioritizer]
    
    subgraph Front_Queues [Front Queues]
        direction LR
        F1[f1]
        F2[f2]
        FN[fn]
        F1 --- F2 --- FN
    end

    B --> F1
    B --> F2
    B --> FN

    F1 --> C[Front Queue Selector]
    F2 --> C
    FN --> C

    C --> D[Back Queue Router]
    D -->|uses| M[(Mapping Table)]

    subgraph Back_Queues [Back Queues]
        direction LR
        B1[b1]
        B2[b2]
        BN[bn]
        B1 --- B2 --- BN
    end

    D --> B1
    D --> B2
    D --> BN

    B1 --> E[Back Queue Selector]
    B2 --> E
    BN --> E

    subgraph Workers [Worker Threads]
        direction LR
        W1[[Worker Thread 1]]
        W2[[Worker Thread 2]]
        WN[[Worker Thread 3]]
        W1 --- W2 --- WN
    end

    E --> W1
    E --> W2
    E --> WN

```