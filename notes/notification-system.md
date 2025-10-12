# Notification System - Notes

## Problem Statement
Design a notification system capable of sending push notifications, sms as well as email notifications

## High Level Design
### Different types of notifications
1) iOS push notification

```mermaid
flowchart LR
A[Provider] --> B[Apple Push Notification, APN]
B --> C[iOS Device]
```

- A provider has to provide the notification as well as the device token to indicate which device has to receive this notification.
- APN is a remote service provided by Apple to push notification to iOS devices.

2) Android push notification
- Instead of APNs, Firebase Cloud Messaging (FCM) is used. Otherwise the same architecture like that for iOS.

3) SMS message
- Third party sms services like Twilio, Nexmo used.

4) Email
- Many opt for commercial services which offer a better delivery rate and data analytics.

```mermaid
flowchart LR
    subgraph Third_Party_Services [Third Party Services]
        direction TB
        A[APNs]
        B[FCM]
        C[SMS Service]
        D[Email Service]
    end

    A --> I[iOS]
    B --> AND[Android]
    C --> S[SMS]
    D --> E[Email]
```

### Contact info gathering flow
- To send notifications, we need to gather device tokens, mobile numbers or emails.
- This data is stored in a db whenever a user registers with our app.
- Maintain a device table where we can store the device_token and user_id.

### Notification sending/receiving flow
- We can consider a system where we have multiple services that want to send a notification, our notification system that provides endpoints to these services
for creating and sending these notifications and in turn our system is connected to these 3rd party services like APNs and more that will send the notification 
to the appropriate user.
- Issue with have only one instance of the notification system is a SPOF.
- So a better way would be as follows:

```mermaid
flowchart LR
    %% Internal Services
    subgraph Services
        direction TB
        S1[Service 1]
        S2[Service 2]
        SN[Service N]
    end

    %% Notification Servers
    S1 -->|1| NS[Notification Servers]
    S2 -->|1| NS
    SN -->|1| NS

    %% Cache + Database
    NS -->|2| CACHE[Cache Layer]
    CACHE --> DB[(Database)]

    %% Notification Queues
    NS -->|3| IOS[iOS PN Queue]
    NS --> AND[Android PN Queue]
    NS --> SMS[SMS Queue]
    NS --> EMAIL[Email Queue]

    %% Workers
    IOS -->|4| IOSW[Workers]
    AND --> ANDW[Workers]
    SMS --> SMSW[Workers]
    EMAIL --> EMAILW[Workers]

    %% Retry
    IOSW -. retry on error .-> IOS

    %% Third Party Services
    subgraph ThirdParty [Third Party Services]
        direction TB
        APN[APNs]
        FCM[FCM]
        SMSAPI[SMS Service]
        EMAILAPI[Email Service]
    end

    %% External Delivery
    IOSW -->|5| APN -->|6| IOSD[iOS Device]
    ANDW -->|5| FCM -->|6| ANDD[Android Device]
    SMSW -->|5| SMSAPI -->|6| SMSD[SMS Recipient]
    EMAILW -->|5| EMAILAPI -->|6| EMAILD[Email Client]

    %% Styling
    classDef queue fill:#f0f9ff,stroke:#007acc,stroke-width:1px,rx:8,ry:8;
    classDef service fill:#fff,stroke:#666,stroke-width:1px,rx:8,ry:8;
    classDef db fill:#f8f8f8,stroke:#999,stroke-width:1px,rx:8,ry:8;
    classDef worker fill:#eafaf1,stroke:#33a02c,stroke-width:1px,rx:8,ry:8;

    class IOS,AND,SMS,EMAIL queue;
    class IOSW,ANDW,SMSW,EMAILW worker;
    class APN,FCM,SMSAPI,EMAILAPI service;
    class DB db;
```

- Here what we do is not our notification server will also carry out basic validations to verify emails, phone numbers and more. It will query the cache and db
to get the notification template. It will then push the message to the respective queue.
- The cache and db store user data, notification templates.
- Workers are responsible for pulling tasks from their respective queues and then processing the task.

### Overall Flow
1) A service calls an API exposed by the notification server.
2) The notification server now fetches user data, device token and notification settings from the cache or db.
3) It then sends the event to its respective queue.
4) From there the queues corresponding worker picks up the task and sends it to a third party service.
5) These third party services then send notifications to user devices.

## Design Deep Dive

### Reliability
- A proper retry mechanism is required to ensure that data is not lost. So the workers can also log the notification in a db to ensure no loss of data.
- An interesting fact is that in a ds env, the same noti can be sent multiple times. To prevent duplicate ones from reaching the end user checks are kept on the event id.

### Notification Template
- Saves time and maintains a consistent format.

### Notification Setting
- Can allow the user to opt out. Maintain records in db.

### Rate limiting
- Limiting the number of notifications a user receives.

### Retry mechanism

### Security in push notifications
- For iOS or android apps, appKey and appSecret are used to secure push notification APIs.

### Monitor queued notifications
- Monitor how many notifications are getting queued. Too many implies more workers.

### Events tracking
- More like analytics, click rate, unsubsribe rate and so on.


## Overall Final Flow

```mermaid
flowchart LR
    ServiceN[Service N] --> NotificationServers[Notification Servers]
    NotificationServers -->|Authentication & Rate limit| iosPN
    NotificationServers -->|Device info| Cache[Cache]
    Cache --> DB[Device setting / User info DB]

    iosPN --> Workers[Workers]
    Workers -->|Retry on error| iosPN
    Workers --> APNs[APNs]
    APNs --> iOS[iOS Device]

    Workers --> NotificationTemplate[Notification Template]
    Workers --> NotificationLog[Notification Log]

    Workers -->|Sent| AnalyticsService[Analytics Service]
    iOS -->|Click tracking| AnalyticsService
    NotificationServers -->|Send pending| AnalyticsService
```