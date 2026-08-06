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


### Implementation Plan
Phase 1 — Setup & Data Preparation
Create repository
Configure OpenAI
Configure Pinecone
Download one EMA guidance PDF
Implement document loader
Chunk document
Generate embeddings

Deliverable

Searchable vector database.

Phase 2 — Core Agent Development
LangGraph workflow
Retrieval node
LLM node
Citation generation
Streamlit UI

Deliverable

Functional regulatory assistant.

Phase 3 — Integration & Testing
End-to-end testing
Prompt refinement
Retrieval evaluation
Error handling
Logging

Deliverable

Stable MVP.

Phase 4 — Deployment & Monitoring

Future phase

n8n scheduling
Daily monitoring
Email notifications
Docker deployment
GitHub Actions