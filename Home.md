# Digital National Library: User Actions & AI Components

## Table of Contents
- [Overview](#overview)  
- [Workflow Summary](#workflow-summary)  
- [1️⃣ Upload Content](#1️⃣-upload-content)  
- [2️⃣ Search Content](#2️⃣-search-content)  
- [3️⃣ Click Preview](#3️⃣-click-preview)  
- [4️⃣ Recommendations (Registered Users Only)](#4️⃣-recommendations-registered-users-only)  
- [Visual Diagram](#visual-diagram)  


## Overview
This page describes the **core workflows** of the Digital National Library platform, showing how **user actions** interact with **services and AI components**. The system is designed to be **modular, scalable, and event-driven**, supporting content upload, search, preview, and personalized recommendations.


## Workflow Summary
The platform uses **microservices** and **AI components** to handle different tasks:  
- **Data Service**: Stores content, metadata, and user interactions.  
- **API Gateway**: Routes requests and validates authentication (JWT).  
- **Identity Service**: Verifies logged-in users for recommendations.  
- **AI Components**: Handle classification, tagging, summarization, indexing, and recommendations.  
- **Search Index**: Stores searchable content and AI-generated metadata for fast retrieval.  

## 1️⃣ Upload Content
**Action:** User uploads content through the UI.  
**Flow:** User → API Gateway → Data Service → emits ContentAdded Event → Classification & Tagging AI → Updates Metadata & Indexing AI → Search Index  
**Notes:** Upload triggers **asynchronous AI processing** to classify and tag content, then update the search index for fast retrieval.

## 2️⃣ Search Content
**Action:** User searches for content.  
**Flow:** User → API Gateway → Data Service → Queries Search Index → Summarization AI → Return Summarized Results → UI Displays  
**Notes:** Summarization AI generates content previews dynamically. This works for **all users**, registered or guest.


## 3️⃣ Click Preview
**Action:** User clicks on a content item to preview it.  
**Flow:** User → API Gateway → Summarization AI → Generates Content Preview → UI Displays  
**Notes:** Provides a quick summary of the content on-demand.

## 4️⃣ Recommendations (Registered Users Only)
**Action:** Logged-in users request personalized recommendations.  
**Flow:** User → API Gateway → Identity Service (JWT verification) → Recommendation AI → Personalized Recommendations → UI Displays  
**Notes:** Recommendations are only available to **authenticated users**. The AI component uses **user profile and preferences** for personalization.

## Visual Diagram

User Actions                     Services / AI Components

1️⃣ Upload Content
User ──Upload────► API Gateway ──► Data Service ──► emits ContentAdded Event ──► Classification & Tagging AI ──► Updates Metadata & Indexing AI ──► Search Index

2️⃣ Search Content
User ──Search────► API Gateway ──► Data Service ──► Queries Search Index ──► Summarization AI ──► Return Summarized Results ──► UI Displays

3️⃣ Click Preview
User ──Click────► API Gateway ──► Summarization AI ──► Generates Content Preview ──► UI Displays

4️⃣ Recommendations (Registered Users Only)
User ──Login────► API Gateway ──► Identity Service (JWT verification) ──► Recommendation AI ──► Personalized Recommendations ──► UI Displays

