# About me 
### Full name: Anani Thierry Kassa
### Student ID: 041140713

# Cloud Service Providers Comparison Report


## 1. Executive Summary

If you're building a real-time web app, you need fast API responses, solid pub/sub or WebSocket infrastructure, and good state management. AWS, Azure, and GCP all have mature tools for this, but they each have their own strengths.

AWS really shines for front-end-heavy projects thanks to **AppSync** (their managed GraphQL service), WebSocket support in API Gateway, and serverless options like Lambda. Azure has this awesome **Web PubSub** service that's specifically  built for handling massive WebSocket connections, plus their enterprise-grade **API Management** system is pretty robust. GCP is great for global messaging with **Pub/Sub**, and their **Cloud Run** service handles WebSockets while integrating smoothly with **Dataflow** for processing streaming data. (Google Cloud, n.d.).

**Key recommendations:** If you're doing GraphQL subscriptions, go with AWS AppSync—it's super developer-friendly. For huge WebSocket workloads, Azure Web PubSub is your best bet. For teams that prefer global message distribution and tight integration with data analytics, GCP Pub/Sub combined with Cloud Run and Dataflow is highly effective.

## 2. Introduction

This comparison aims to evaluate how AWS, Azure, and GCP support real-time web applications, particularly focusing on RESTful APIs, GraphQL, WebSockets, data streaming, and real-time analytics.

**Quick Overview:**
- **AWS:** Offers extensive serverless and fully managed services, including API Gateway, AppSync, Kinesis, and Lambda.  
- **Azure:** Tailored for enterprises, Azure provides API Management, Azure Web PubSub, Event Hubs, and Stream Analytics.  
- **GCP:** Emphasizes scalability and simplicity, with Pub/Sub for messaging, Dataflow for analytics, and Cloud Run for serverless container-based real-time services.

## 3. Service Comparison

### a) RESTful API Services

- **AWS:** Provides **API Gateway**, which supports REST, HTTP, and WebSocket APIs, tightly integrated with Lambda, Cognito, and AWS WAF (AWS, n.d.). Pricing is usage-based (requests + data transfer).  
- **Azure:** Uses **API Management (APIM)** to provide a full API lifecycle, developer portal, security policies, and multi-tier pricing (Consumption, Developer, Standard, Premium).  
- **GCP:** Offers **Cloud Endpoints** and **API Gateway**, which can route to Cloud Run or Cloud Functions. Pricing is based on request count and egress (Google Cloud, n.d.).

### b) GraphQL Services

- **AWS:** The **AppSync** service supports GraphQL queries, mutations, and subscriptions, integrating with data sources such as DynamoDB, Lambda, and RDS (AWS, n.d.).  
- **Azure:** APIM supports GraphQL APIs, including schema import and proxying, but lacks a dedicated managed GraphQL product; developers often use Azure Functions or third-party GraphQL platforms.  
- **GCP:** There is no first-party managed GraphQL service equivalent to AppSync; typical solutions rely on **Apollo** or **Hasura** running on Cloud Run or Cloud Functions (Google Cloud, n.d.).

### c) WebSocket Services

- **AWS:** API Gateway supports WebSocket APIs, allowing stateful real-time communication and integration with Lambda functions.  
- **Azure:** **Azure Web PubSub** is a managed service built for large-scale WebSocket and pub/sub messaging scenarios (Microsoft, n.d.).  
- **GCP:** WebSocket support is typically done via **Cloud Run**, or alternatively using Firebase Realtime Database / Firestore or third-party brokers for heavy-scale WebSocket usage.

### d) Data Streaming Services

- **AWS:** Offers **Kinesis Data Streams** and **Kinesis Data Firehose**, which enable scalable data ingestion with durable shard-based streams.  
- **Azure:** Offers **Event Hubs**, which can ingest millions of events per second and supports Kafka protocol compatibility.  
- **GCP:** Provides **Pub/Sub**, a global messaging system, and **Pub/Sub Lite**, which is a lower-cost zonal alternative (Google Cloud, n.d.).

### e) Stream Analytics

- **AWS:** **Kinesis Data Analytics**, based on Apache Flink, supports in-flight data transformations, windowed aggregations, and more.  
- **Azure:** Uses **Azure Stream Analytics**, a SQL-like streaming query language that integrates with Event Hubs, IoT Hub, and Power BI.  
- **GCP:** Uses **Dataflow**, based on Apache Beam, for unified stream and batch processing, tightly integrated with Pub/Sub and BigQuery (Google Cloud, n.d.).

## 4. Use Case Analysis

### Use Case A — Building a Global Live Chat App  
**Requirements:** Low-latency 1:1 or group messaging, presence, GraphQL subscriptions.  
**Recommendation:** **AWS (AppSync + API Gateway WebSocket + Lambda + DynamoDB)** — AppSync makes GraphQL subscriptions easy, API Gateway's WebSocket support handles connections, and DynamoDB or Lambda manages the state.

### Use Case B — Real-Time Collaboration Tool with Lots of Users  
**Requirements:** Thousands of concurrent WebSocket clients, group messaging, enterprise-level API control.  
**Recommendation:** **Azure (Web PubSub + API Management)** — Web PubSub is built specifically for massive WebSocket workloads with pub/sub patterns, and API Management gives you enterprise-level governance and security.

## 5. Conclusion

All three platforms—AWS, Azure, and GCP—have solid options for building real-time web apps. AWS is your go-to for GraphQL-focused, serverless front-ends. Azure excels at large-scale WebSocket connectivity with enterprise controls. GCP gives you a straightforward global messaging platform combined with serverless containers. Pick the one that fits your project's needs, how you want to operate, and what ecosystem you're already working in.

## AI Usage Disclosure

I used generative AI to help structure this README. I verified and edited the draft against official cloud provider documentation to ensure accuracy and completeness.

## References

1. Amazon Web Services. (n.d.). *AWS AppSync*. Retrieved from https://aws.amazon.com/appsync/  
2. Amazon Web Services. (n.d.). *Amazon API Gateway WebSocket APIs*. Retrieved from https://docs.aws.amazon.com/apigateway/latest/developerguide/apigateway-websocket-api.html  
3. Google Cloud. (n.d.). *Cloud Run*. Retrieved from https://cloud.google.com/run  
4. Google Cloud. (n.d.). *Cloud Pub/Sub*. Retrieved from https://cloud.google.com/pubsub  
5. Google Cloud. (n.d.). *Dataflow*. Retrieved from https://cloud.google.com/dataflow  
6. Microsoft Corporation. (n.d.). *Azure Web PubSub*. Retrieved from https://learn.microsoft.com/azure/azure-web-pubsub  
7. Microsoft Corporation. (n.d.). *Azure API Management*. Retrieved from https://learn.microsoft.com/azure/api-management  
8. Microsoft Corporation. (n.d.). *Azure Event Hubs*. Retrieved from https://learn.microsoft.com/azure/event-hubs  
9. Microsoft Corporation. (n.d.). *Azure Stream Analytics*. Retrieved from https://learn.microsoft.com/azure/stream-analytics  

