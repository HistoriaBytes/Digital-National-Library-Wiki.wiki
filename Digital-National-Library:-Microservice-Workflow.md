


## Table of Contents

* [[Overview](https://chatgpt.com/?temporary-chat=true#overview)](#overview)
* [[Workflow Summary](https://chatgpt.com/?temporary-chat=true#workflow-summary)](#workflow-summary)
* [[1️⃣ Publish Event](https://chatgpt.com/?temporary-chat=true#1%EF%B8%8F%E2%83%A3-publish-event)](#1️⃣-publish-event)
* [[2️⃣ Route Event](https://chatgpt.com/?temporary-chat=true#2%EF%B8%8F%E2%83%A3-route-event)](#2️⃣-route-event)
* [[3️⃣ Consume Event](https://chatgpt.com/?temporary-chat=true#3%EF%B8%8F%E2%83%A3-consume-event)](#3️⃣-consume-event)
* [[Visual Diagram](https://chatgpt.com/?temporary-chat=true#visual-diagram)](#visual-diagram)

## Overview

This page describes the **microservice architecture** of the Digital National Library platform, showing how **events** are published, routed, and consumed by different services. The system uses **event-driven design** with RabbitMQ (TabbiqMQ) to keep services **loosely coupled, scalable, and asynchronous**.



## Workflow Summary

The platform uses **microservices** and **message-driven architecture** to handle content and AI workflows:

* **Publisher Service**: Sends events when content is created or updated.
* **Exchange**: Routes messages to the appropriate queue(s) using routing keys.
* **Queue**: Stores messages until consumed by a microservice.
* **Consumer Service**: Processes messages asynchronously (e.g., AI analysis, search indexing, notifications).
* **Dead Letter Queue**: Handles failed messages for reliability.


## 1️⃣ Publish Event

**Action:** A microservice (e.g., Content Service) publishes an event.
**Flow:**


Publisher Service → Serialize to JSON → Send to Exchange with Routing Key

**Notes:** Publishers **do not need to know the consumers**. Events are always **JSON** for interoperability.


## 2️⃣ Route Event

**Action:** Exchange routes events to queues based on routing keys.
**Flow:**

Exchange → Queue(s) (based on Routing Key)


**Notes:** Exchanges are typically **direct** or **topic** type. Multiple consumers can listen to the same event.


## 3️⃣ Consume Event

**Action:** Consumer microservices receive and process events asynchronously.
**Flow:**


Queue → Consumer Service → Process Event → Acknowledge → Handle Errors (optional DLQ)


**Notes:**

* Ensure **idempotency** to avoid duplicate processing.
* Use **Dead Letter Queue (DLQ)** to capture failed messages.
* Common consumers: AI Service, Search Service, Notification Service.



## Visual Diagram

Publisher Service                     Exchange / Queue                     Consumer Services

1️⃣ Publish Event
Content Service ──Publish────► Exchange ──Routing Key──► Queue ──► AI Service (Classification, Tagging)

2️⃣ Route Event
Exchange ──Routing Key──► Queue ──► Search Service (Indexing)

3️⃣ Consume Event
Queue ──Message────► Notification Service ──► Sends Alerts / Recommendations

