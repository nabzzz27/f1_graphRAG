# F1 GraphRAG: An Agentic System for Formula 1 History

## 1. Project Overview

This project is a deep-dive into building an advanced Retrieval-Augmented Generation (RAG) system using a Knowledge Graph. It leverages a comprehensive Formula 1 dataset (1950-2020) to answer complex, multi-hop questions that are difficult for traditional vector-search-based RAG systems.

The core of the project is an **Iterative Graph Traversal Agent** built with LangGraph. This agent acts as a reasoning engine, using a set of tools to explore the knowledge graph, ensuring that answers are factually grounded, transparent, and explainable.

### 1.1. The Problem: Beyond Semantic Search

Standard RAG systems excel at finding text chunks that are semantically similar to a user's query. However, they struggle with questions requiring logical reasoning across multiple, discrete pieces of information.

**Example Question:** _"Which drivers won their first race with a constructor who used a V10 engine?"_

*   **Standard RAG Failure:** It might find separate documents about "first wins," "V10 engines," and specific constructors, but it can only **infer** the connection between them, leading to a high risk of hallucination.
*   **Graph RAG Success:** It translates the question into a precise traversal across a graph of structured facts: `Driver -> Result (first win) -> Constructor -> Engine`. The answer is the provable result of this traversal, not an inference.

This project aims to build a system that succeeds where standard RAG fails, justifying the use of a more complex but powerful graph-based architecture.

### 1.2. Features & Priorities

#### Must-Haves (MVP)
1.  **Neo4j Knowledge Graph:** A robust graph database populated with the F1 dataset, modeling drivers, constructors, races, circuits, and results as interconnected entities.
2.  **Vector-Powered Entity Linking:** A local ChromaDB vector store to accurately map natural language terms (e.g., "Silver Arrows") to specific entities in the graph (e.g., the `Mercedes` constructor node).
3.  **Iterative Graph Traversal Agent:** A stateful agent built with LangGraph that uses a toolset to intelligently explore the knowledge graph and answer multi-hop questions.
4.  **Streamlit Chatbot UI:** An interactive web interface for users to ask questions and receive answers.
5.  **Explainable AI via Visualization:** A component that renders the specific subgraph traversed by the agent to generate its answer, providing transparency and trust.

#### Nice-to-Haves (Post-MVP)
1.  **Agentic Web Search:** A fallback tool for the agent to answer out-of-scope questions by searching the internet.
2.  **Learning-to-Rank (LTR):** Implementation of an ML model to resolve ambiguities (e.g., ranking "Michael Schumacher" higher than "Ralf Schumacher" for a generic query).

---

## 2. System Architecture & Tech Stack

The system is designed with a modular Python backend, a cloud-hosted graph database, and a lightweight web interface.

### 2.1. High-Level Architecture

+-----------------------+
User ----> | Streamlit UI | (Frontend: Browser)
+-----------------------+
| (HTTP Requests)
V
+-----------------------+
| Python Backend (API) |
|-----------------------|
| LangGraph Agent | --> (LLM API Calls: Groq/Llama3)
|-----------------------|
| Agent Tools: |
| - Entity Linker | --> ChromaDB (Vector Store)
| - Graph Querier | --> Neo4j AuraDB (Graph Database)
+-----------------------+

### 2.2. Tech Stack

| Component      | Technology                                    | Justification                                                                                                |
|----------------|-----------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| **Frontend**     | Streamlit                                     | Pure Python framework, ideal for rapid development of data-centric apps and chatbots.                        |
| **Backend**      | Python, LangChain, LangGraph                  | Industry-standard for building LLM applications. LangGraph provides the framework for our stateful agent.      |
| **Graph DB**     | Neo4j AuraDB (Free Tier)                        | Managed, cloud-hosted, and powerful. Cypher is the standard for querying labeled property graphs.          |
| **Vector Store** | ChromaDB                                      | Lightweight, open-source, and easy to run locally for our entity-linking needs.                              |
| **LLM**          | Groq API (Llama3 70B)                         | Provides elite reasoning capabilities with extremely low latency, which is critical for a responsive agent. |
| **Data Tools**   | Pandas                                        | Used for the one-time ETL script to process CSVs and populate the knowledge graph.                         |

### 2.3. Data Flow of a User Query

1.  **User Input:** A user asks a question in the Streamlit UI (e.g., "How many races did Alonso win for Ferrari?").
2.  **Entity Linking:** The agent's first tool embeds "Alonso" and "Ferrari" and queries ChromaDB to resolve them to their unique node IDs in the graph.
3.  **Agentic Reasoning:** The LangGraph agent, now aware of the specific entities, uses the LLM to form a plan and generate a precise Cypher query.
4.  **Graph Execution:** The agent's graph querying tool executes the Cypher query against the Neo4j AuraDB.
5.  **Synthesis & Response:** The structured data from Neo4j is passed back to the LLM to synthesize a final natural language answer.
6.  **Visualization:** The agent also prepares the subgraph data (nodes and edges) from the query result.
7.  **UI Display:** The final answer and the interactive graph visualization are sent to the Streamlit UI and displayed to the user.