# Project Documentation

**AI Lost & Found Assistant – Group 8**

## Overview

This directory contains the official project documentation of the AI Lost & Found Assistant. It includes the project presentation and system design document, describing the proposed solution, technical requirements, architecture, and development approach.

## Repository Structure

```text
Documentation/
│
├── README.md
│
├── AI Lost & Found Assistant – Group 8.pptx
│
└── AI_Lost_and_Found_Assistant_System_Design_Document.docx
```

## 1. Project Presentation

**File:** `AI Lost & Found Assistant – Group 8.pptx`

The presentation provides an overview of the project, including:

- Project Introduction and Team Members
- Problem Statement and Proposed Solution
- Key Features of the Application
- Ten Technical Requirements
- Technology Stack

## 2. System Design Document

**File:** `AI_Lost_and_Found_Assistant_System_Design_Document.docx`

The System Design Document explains the proposed technical design and architecture, covering:

- Problem Statement and Expected Outcomes
- Functional Design and Application Workflow
- Technology Stack and Selection Reasons
- RAG Architecture and Policy Information Retrieval
- MCP Server and Five Core MCP Tools
- Overall System Architecture
- Security and Authorization
- Admin-Based Claim Verification

## 3. Five Core MCP Tools

The system design document describes the following five MCP tools:

1. **Create Item Tool** – Saves lost or found item details.
2. **Search Items Tool** – Retrieves available found-item records.
3. **Create Claim Tool** – Saves student claim requests.
4. **Get Claim Status Tool** – Retrieves the current claim status.
5. **Update Claim Status Tool** – Updates claim status after admin verification.

## 4. Technology Stack

| Component | Technology |
|---|---|
| Frontend | Streamlit |
| Backend | Python, FastAPI |
| AI Matching | Sentence Transformers |
| LLM Provider | Groq API (Qwen Model) |
| RAG Framework | LangChain |
| Vector Store | FAISS |
| Database | SQLite |
| MCP Integration | Python MCP SDK |

## 5. Project Architecture

The proposed system consists of three major functional components:

- **AI Module:** Performs similarity-based matching of lost and found item descriptions and supports natural-language response generation.
- **RAG Module:** Retrieves relevant information from college policy documents using LangChain and FAISS.
- **MCP Server:** Provides database operations through five dedicated MCP tools.

The FastAPI backend coordinates these components, while SQLite stores student, item, and claim records.

## 6. Security and Authorization

- AI cannot directly modify the database.
- AI cannot approve or reject claims.
- Admin verifies ownership proof and makes final claim decisions.
- Backend coordinates database operations through MCP tools.
- Role-based access controls protect student and admin operations.
- Students can access only their authorized claim information.

---

**Team:** Group 8
**Project:** AI Lost & Found Assistant

*Connecting Lost Belongings with Their Rightful Owners Through AI.*
