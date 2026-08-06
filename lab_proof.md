## MVP

narrowed scope: 

> **AI Regulatory Intelligence Agent for Pharmaceutical Regulatory Updates**
> 

The first version monitors **EMA and FDA** only, ingests regulatory news and guidance, stores them in a vector database, and answers questions with citations. Everything else (AI Act, MDR, PubMed, etc.) becomes future work.

The MVP is successful if

- a regulatory document is successfully ingested,
- stored in the vector database,
- retrieved through semantic search,
- summarized by the LLM,
- and the response includes references to the original document.
- 

---

# Autonomous Agent Project Plan

## 1. Use Case

### Problem Statement

Regulatory Affairs professionals must continuously monitor multiple regulatory authorities (e.g., EMA and FDA) for new guidance, announcements, safety communications, and policy updates. This process is largely manual, time-consuming, and increases the risk of missing important regulatory changes.

The proposed AI Regulatory Intelligence Agent automates regulatory document collection, indexing, summarization, and question answering, enabling professionals to quickly understand new regulatory developments while always referencing the original source.

### Target Users

Primary Users

- Regulatory Affairs Specialists
- Regulatory Affairs Managers

Secondary Users

- Quality Assurance
- Clinical Operations
- Medical Affairs
- Pharmacovigilance Teams
- Regulatory Consultants
- Pharmaceutical and MedTech companies

### Current Process

Currently, professionals must: visit multiple regulatory websites, subscribe to newsletters, search for updated guidance manually, compare documents, summarize relevant changes, distribute information internally

This repetitive workflow consumes significant time and introduces the possibility of overlooking critical updates.

Alternatively one can use enterprise products costing thousands of euros per year: Cortellis, Clarivate regulatory intelligence products, PharmaLex services, Veeva Vault, IQVIA regulatory solutions

## 2. Technology Selection Framework

| external knowledge | Large regulatory documents exceed the LLM context window and change frequently | RAG |
| --- | --- | --- |
| external systems | External APIs and document repositories: EMA, FDA, RSS, PDF documents | API, (MCP?) |
| multi-step reasoning | Retrieve relevant documents → rilter relevant sections → summarize → answer questions → provide citations | LangGraph |
| integration with business systems | MVP - no. Future versions - email notification, share point, slack, etc |  |
| Autonomous | MVP - no. Production - Scheduled daily execution | n8n |

### Selected Technology Stack

| Component | Technology | Justification |
| --- | --- | --- |
| LLM | GPT-5.5 | Strong reasoning, summarization, tool use |
| Agent Framework | LangGraph | Explicit workflow control, retry handling, future scalability |
| RAG | LangChain | Mature document ingestion and retrieval components |
| Vector Database | Pinecone | Cloud-native, scalable semantic search |
| Embeddings | OpenAI Embeddings | High-quality semantic retrieval |
| Workflow Orchestration | n8n | Scheduling, automation, notifications |
| UI | Streamlit | Rapid prototyping |
| Source Documents | EMA, FDA PDFs | Public, authoritative regulatory content |

## 3. MVP Scope

### All Possible Features

- Monitor EMA updates
- Monitor FDA updates
- Daily scheduled monitoring
- Regulatory document ingestion
- PDF parsing
- Semantic search
- Regulatory chatbot
- Question answering
- Citation support
- Regulatory change summaries
- Email digest
- Slack notifications
- Teams integration
- AI Act monitoring
- MDR monitoring
- IVDR monitoring
- Impact analysis
- Compare document versions
- Search by therapeutic area
- Dashboard
- User authentication
- Feedback collection
- Document tagging
- Regulatory timeline
- Audit logging

### MVP Features (Must Have)

- Ingest one regulatory PDF
- Chunk document
- Create embeddings
- Store in Pinecone
- Retrieve relevant chunks
- Answer user questions
- Provide citations
- Simple Streamlit interface

### Should Have (Version 2)

- Multiple documents
- EMA + FDA ingestion
- Automatic document download
- Daily updates
- Email notifications
- Better document ranking

### Nice to Have (Version 3+)

- AI Act support
- MDR
- IVDR
- Interactive dashboard
- Impact assessment
- Compare document versions
- User feedback loop
- Multi-language support
- Slack integration
- Teams integration

### MVP Boundaries

| Included | Excluded |
| --- | --- |
| • One regulatory document
• Manual upload
• RAG pipeline
• Question answering
• Streamlit interface | • Scheduling
• Authentication
• Notifications
• Multiple agencies
• Monitoring
• Analytics |

### Success Metrics

- Questions answered correctly
- Source citation included
- Retrieval accuracy
- Response time under 10 seconds
- Successful end-to-end workflow execution

## 4. Risk Assessment

| Risk | Probability | Impact | Mitigation |
| --- | --- | --- | --- |
| API rate limits | Medium | Medium | Cache requests, batching |
| Hallucinations | Medium | High | RAG + mandatory citations |
| Incorrect retrieval | Medium | High | Better chunking and reranking |
| Integration failures | Low | Medium | Retry logic |
| Large PDFs | Medium | Medium | Chunking strategy |
| High API costs | Medium | Medium | Cache embeddings, use smaller models where appropriate |
| User distrust | Medium | High | Show source documents |
| Scope creep | High | High | Strict MVP definition |
| Poor document quality | Low | Medium | Official sources only |
| Regulatory websites change | Medium | Medium | Modular ingestion connectors |

	mitigation
technical risks:	
RSS feeds changing	Use modular connectors
LLM hallucination	Always cite source documents
Large regulations	RAG
Duplicate documents	Hashing + metadata
Business risks:	
People don't trust AI	Always provide links to the official regulation
Users overwhelmed	Daily digest with only changes
Legal risks:	
Giving legal advice	statement: informational purposes only

## 5. Implementation Plan

### Phase 1 — Setup & Data Preparation

- Create repository
- Configure OpenAI
- Configure Pinecone
- Download one EMA guidance PDF
- Implement document loader
- Chunk document
- Generate embeddings

Deliverable

Searchable vector database.

---

### Phase 2 — Core Agent Development

- LangGraph workflow
- Retrieval node
- LLM node
- Citation generation
- Streamlit UI

Deliverable

Functional regulatory assistant.

---

### Phase 3 — Integration & Testing

- End-to-end testing
- Prompt refinement
- Retrieval evaluation
- Error handling
- Logging

Deliverable

Stable MVP.

---

### Phase 4 — Deployment & Monitoring

Future phase

- n8n scheduling
- Daily monitoring
- Email notifications
- Docker deployment
- GitHub Actions

## 6. Success Metrics

#### Functional

- Successful ingestion of a regulatory PDF.
- Accurate retrieval of relevant document sections.
- Correct, grounded answers generated by the LLM with citations.
- End-to-end workflow executes without errors.

#### User

- A regulatory professional can ask a question in natural language and receive a useful answer in under 10 seconds.
- Responses reference the original regulatory document, increasing trust and traceability.

#### Technical

- Retrieval returns relevant chunks for representative queries.
- The system is modular enough to extend from one document to multiple agencies without redesigning the architecture.

## Minimal Prototype (Planning)

To validate the architecture before adding automation, the prototype will deliberately focus on the smallest end-to-end workflow.

### Prototype Scope

- Use **one publicly available EMA PDF** as the knowledge source.
- Parse and chunk the document.
- Generate embeddings and store them in **Pinecone**.
- Build a **LangGraph** workflow with three nodes:
    1. **Retrieve** – fetch relevant chunks from Pinecone.
    2. **Generate** – use GPT-5.5 (GPT4o-mini while developing) to answer based only on retrieved context.
    3. **Respond** – return the answer with citations.
- Create a minimal **Streamlit** interface with a single text input and answer output.
- Trigger the workflow manually (no n8n scheduling yet).

### Prototype Validation

The prototype will be considered successful if:

- The document is indexed correctly.
- A user question retrieves the appropriate content.
- The generated answer is grounded in the retrieved text.
- Citations to the source document are included.
- The end-to-end workflow executes successfully.

### Expected Deliverables

- LangGraph workflow definition.
- Pinecone index containing one regulatory document.
- Minimal Streamlit interface.
- One successful execution trace.
- Example input query and corresponding output with citations.

This prototype provides a solid foundation for future extensions such as automatic document ingestion, daily monitoring with n8n, support for multiple regulatory agencies, and notification workflows while keeping the initial implementation focused and achievable.