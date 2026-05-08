Contoso HR Copilot: Enterprise RAG Implementation
An intelligent HR assistant built using Azure OpenAI (GPT-4o-mini) and Azure AI Search. This project implements a Retrieval-Augmented Generation (RAG) architecture to provide accurate, cited answers from unstructured corporate policy documents stored in Azure Blob Storage.

🚀 Project Overview
This application solves the problem of "AI Hallucinations" by grounding the model in a specific knowledge base (The Contoso Employee Handbook). Instead of relying on general knowledge, the system searches private documents to provide verified answers regarding leave policies, health benefits, and company conduct.

🛠️ Technical Architecture
1)The project follows a standard RAG workflow:
2)Data Ingestion: PDF/Unstructured documents are stored in Azure Blob Storage.
3)Indexing: Azure AI Search crawls the storage, cracks the documents, and creates a searchable keyword index.
4)Retrieval: When a user asks a question, the system queries the search index to find the most relevant text chunks.
5)Augmentation: The retrieved text is sent to Azure OpenAI as context.
6)Generation: The model generates a natural language response with citations (e.g., [doc1]).

⚙️ Tech Stack
Frontend: HTML5, CSS3 (Fluent UI Design), JavaScript (ES6+)
AI Orchestration: Azure OpenAI Service (GPT-4o-mini)
Search Engine: Azure AI Search
Cloud Hosting: Azure Blob Storage & App Service

📸 Interface Preview
Professional UI: Modern chat interface using Microsoft’s Fluent UI design language.
Markdown Support: Automatic formatting of bold text, bullet points, and numbered lists.
Citations: Every answer includes a source tag to ensure data transparency.

🛡️ Security Note
This repository contains a frontend prototype. For security purposes, all API Keys and Endpoints have been removed from the public code. In a production environment, these would be managed via Azure Key Vault and a secure backend proxy.
