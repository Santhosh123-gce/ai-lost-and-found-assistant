AI LOST & FOUND ASSISTANT

System Design Document

1. Problem Statement

In colleges, students frequently lose personal belongings such as wallets, watches, ID cards and other valuable items. Finding these items is difficult because lost and found information is usually shared manually or through informal communication.

Our project aims to develop an AI-powered Lost & Found Assistant that helps students report lost items, search for possible matching found items and claim their belongings through admin verification.

Expected Outcome:

- Easy reporting of lost and found items.
- AI-based matching of lost and found items.
- Secure claim submission and admin verification.
- Claim status tracking.
- Policy-related assistance using RAG.

2. Functional Design

Main Features

1. Lost Item Reporting: Students can report their lost belongings with item descriptions, date and location.
2. Found Item Reporting: Staff or authorized users can register found items.
3. Smart Item Search: Students can search for possible found items using natural-language descriptions.
4. AI-Based Matching: Sentence Transformers compare lost and found item descriptions and identify possible matches.
5. Claim Submission: Students can select a matched item and submit ownership proof.
6. Admin Verification: Admin reviews the claim and approves or rejects it.
7. Claim Status Tracking: Students can check their claim status.
8. Policy Assistance: RAG retrieves relevant college policy information and helps answer student questions.
9. Notifications: Students receive match alerts and claim status updates, if notification integration is implemented.

Application Flow

A. Lost Item Search and Matching

1. Student enters an item description through the Streamlit Web App.
2. FastAPI Backend receives the request.
3. Backend invokes the MCP Search Items Tool to retrieve available found-item records from SQLite.
4. Retrieved item descriptions are sent to the AI Matching Module.
5. Sentence Transformers converts descriptions into embeddings.
6. Similarity comparison identifies possible matching items.
7. Matching results are displayed in the Streamlit interface.

Example: A student enters "I lost my black colour wallet." The system searches available found items and identifies possible matches such as "Black leather wallet."

B. Claim Management

1. Student views and selects a possible matching item.
2. Student submits a claim with ownership proof.
3. FastAPI invokes the MCP Create Claim Tool.
4. Claim details are saved in SQLite with Pending status.
5. Admin reviews the claim and ownership proof.
6. Admin approves or rejects the claim.
7. FastAPI invokes the MCP Update Claim Status Tool.
8. Claim status is updated in SQLite.
9. Student checks the updated status using the MCP Get Claim Status Tool.

C. Policy Question and Answer

1. Student asks a question related to college Lost & Found policies.
2. FastAPI routes the question to the RAG Module.
3. RAG retrieves relevant information from the FAISS Vector Store.
4. Retrieved information is provided as context to the LLM.
5. LLM generates an answer based on the retrieved policy information.
6. Answer is displayed to the student.

3. Technology Stack

Technology| Purpose| Reason for Selection
Python| Programming Language| Supports AI, backend and RAG development.
Streamlit| Frontend| Helps create a simple interactive web interface.
FastAPI| Backend Framework| Handles API requests and coordinates system modules.
Sentence Transformers| AI Matching| Generates text embeddings for similarity comparison.
Groq API| LLM Provider| Provides LLM capabilities for natural-language understanding and response generation.
Qwen Model| LLM| Used through Groq API for generating natural-language responses.
LangChain| RAG Framework| Helps with document loading, text splitting and retrieval workflow.
FAISS| Vector Store| Stores and searches document embeddings efficiently.
SQLite| Database| Stores student, item and claim information.
Python MCP SDK| MCP Library| Helps develop the MCP Server and expose database operations as tools.

Note: Our current planned LLM provider is Groq API with a Qwen model, not an OpenAI-hosted model. The exact Qwen model version will be finalized during implementation.

4. RAG (Retrieval-Augmented Generation)

Purpose of RAG

The RAG module handles questions related to college Lost & Found policies. It retrieves relevant information from policy documents and provides the information as context to the LLM to generate answers.

Documents Used

- College Lost & Found policy PDF.
- Lost item reporting guidelines.
- Found item submission procedures.
- Ownership verification rules.
- Claim approval and collection procedures.

If an official college policy PDF is unavailable, a sample policy document will be prepared for project demonstration and identified as a sample.

Document Processing and Storage

1. Document Loading: Load the college policy PDF using a LangChain document loader.
2. Text Extraction: Extract text from the PDF.
3. Text Splitting: Split the extracted text into smaller chunks using LangChain Text Splitter.
4. Embedding Generation: Convert each text chunk into a numerical vector using an embedding model.
5. Storage: Store the vectors and their corresponding text chunks in the FAISS Vector Store.
6. Retrieval: When a student asks a policy-related question, convert the question into an embedding and search for relevant chunks in FAISS.
7. Answer Generation: Provide the retrieved information as context to the LLM to generate an answer.

Sample Questions RAG Should Answer

- How can I report a lost item?
- What is the procedure to claim a found item?
- What proof is required to claim an item?
- Who verifies the ownership of an item?
- What happens after a claim is approved?

Why RAG?

RAG is used for retrieving relevant information from unstructured documents such as college policy PDFs. It helps the LLM generate answers based on the available policy information.

RAG does not directly manage student records, item records or claim status.

5. MCP Server

Purpose of MCP Server

The MCP Server provides tools to perform specific operations on the application's SQLite database.

FastAPI Backend decides which MCP tool should be invoked based on the user's request. The backend communicates with the MCP Server to execute the required operation.

MCP Tools – Five Core Functions

1. Create Item Tool

Function Name: "create_item"

Purpose: Saves new lost or found item details in SQLite.

Input:

- student_id
- item_description
- item_type (Lost / Found)
- date
- location

Output:

- item_id
- confirmation message

Example Request:

{
  "student_id": "S101",
  "item_description": "Black colour wallet",
  "item_type": "Lost",
  "date": "2026-12-28",
  "location": "College Library"
}

Example Output:

{
  "item_id": "I101",
  "message": "Item details saved successfully"
}

2. Search Items Tool

Function Name: "search_items"

Purpose: Retrieves available found-item records based on the search criteria.

Input:

- item_description
- item_type

Output:

- List of retrieved item records.

Example Request:

{
  "item_description": "Black colour wallet",
  "item_type": "Found"
}

Example Output:

{
  "items": [
    {
      "item_id": "I102",
      "description": "Black leather wallet",
      "location": "College Library"
    }
  ]
}

The AI Matching Module compares the retrieved descriptions using similarity scores to identify possible matches.

3. Create Claim Tool

Function Name: "create_claim"

Purpose: Saves a student's claim request for a selected found item.

Input:

- student_id
- item_id
- ownership_proof (file reference or stored proof location)

Output:

- claim_id
- claim_status

Example Request:

{
  "student_id": "S101",
  "item_id": "I102",
  "ownership_proof": "proof_file_reference"
}

Example Output:

{
  "claim_id": "CL101",
  "status": "Pending"
}

4. Get Claim Status Tool

Function Name: "get_claim_status"

Purpose: Retrieves the current status of a student's claim.

Input:

- claim_id
- student_id

Output:

- claim_id
- current status

Example Request:

{
  "claim_id": "CL101",
  "student_id": "S101"
}

Example Output:

{
  "claim_id": "CL101",
  "status": "Pending"
}

5. Update Claim Status Tool

Function Name: "update_claim_status"

Purpose: Updates the claim status after admin verification.

Input:

- claim_id
- status (Approved / Rejected)

Output:

- updated claim status
- confirmation message

Example Request:

{
  "claim_id": "CL101",
  "status": "Approved"
}

Example Output:

{
  "claim_id": "CL101",
  "status": "Approved",
  "message": "Claim status updated successfully"
}

Why RAG and MCP Are Used for Different Tasks

RAG| MCP
Retrieves information from policy documents.| Performs database-related operations.
Works with unstructured PDF content.| Works with structured student, item and claim records.
Answers policy-related questions.| Saves items, searches records and manages claims.
Uses LangChain and FAISS.| Uses MCP Server and MCP Tools.

Example:

- "What proof is required to claim a found item?" → RAG.
- "Search for a black wallet." → MCP Search Items Tool, followed by AI similarity matching.
- "Submit a claim for this wallet." → MCP Create Claim Tool.
- "What is my claim status?" → MCP Get Claim Status Tool.

Overall System Architecture

Frontend: Streamlit Web App

Backend: FastAPI Backend

Backend coordinates three main modules:

1. AI / LLM Module: Sentence Transformers-based item matching and Groq LLM-based response generation.
2. RAG Module: College policy PDF processing and information retrieval using LangChain and FAISS.
3. MCP Server: Provides five core tools for database operations.

Data Layer:

- SQLite Database – Student, item and claim records.
- FAISS Vector Store – College policy document embeddings and associated text chunks.

Security and Authorization

- AI cannot directly modify the SQLite database.
- AI cannot approve or reject claims.
- Admin is responsible for verifying ownership proof and making claim decisions.
- Backend coordinates database operations through MCP tools.
- Role-based access controls protect student and admin operations.
- Students should only access their authorized claim information.

Conclusion

The AI Lost & Found Assistant combines AI-based item matching, RAG-based policy assistance and MCP-based database operations to provide an organized, secure and user-friendly lost-and-found management system for colleges.
