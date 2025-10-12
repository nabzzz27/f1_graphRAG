# Project Kickoff: Task List

This document outlines the sequential tasks required to build the F1 GraphRAG project. Tasks are organized into four key milestones.

✅ - Task is done

⭕ - Task is ongoing or pending

---

### Milestone 1: Environment Setup & Knowledge Graph Foundation
*(Goal: Get your environment ready and have a fully populated F1 knowledge graph in Neo4j.)*

- [ ] **Environment Configuration**
    - [✅] Create a free Neo4j AuraDB instance and get credentials.
    - [✅] Set up a local Python virtual environment.
    - [✅] Create the `.env` file and add `NEO4J_URI`, `NEO4J_USERNAME`, `NEO4J_PASSWORD`, and `GROQ_API_KEY`.
    - [⭕] Have not made the llm api key yet.
    - [✅] Populate `requirements.txt` with `python-dotenv`, `neo4j`, `pandas`, `streamlit`.
    - [✅] Run `pip install -r requirements.txt`.

- [ ] **Data Ingestion Script (`src/ingestion/load_graph.py`)**
    - [ ] Create a utility class/function in `src/utils/graph_utils.py` to manage the Neo4j connection.
    - [ ] In the ingestion script, implement logic to create uniqueness constraints on the graph for `Driver`, `Constructor`, `Circuit`, and `Race` IDs.
    - [ ] Write a function to read `drivers.csv`, `constructors.csv`, `circuits.csv`, and `races.csv` with Pandas and create the corresponding nodes in Neo4j using `MERGE`.
    - [ ] Write a function to process `results.csv`. For each row:
        - `MATCH` the existing `Driver`, `Constructor`, and `Race` nodes.
        - `CREATE` a new `:Result` node with properties (position, points, status).
        - `CREATE` the relationships between the new `:Result` node and the matched entities.
    - [ ] Run the entire script and verify the graph is populated correctly using the Neo4j Browser.

---

### Milestone 2: Building the Agent's Toolkit
*(Goal: Create the fundamental tools the agent will use to interact with the graph.)*

- [ ] **Entity Linking with Vector Store (`src/tools/entity_linker.py`)**
    - [ ] Add `chromadb-client`, `sentence-transformers`, `langchain-community` to `requirements.txt` and install.
    - [ ] Write a script to populate ChromaDB:
        - [ ] Fetch all `Driver`, `Constructor`, and `Circuit` names and aliases from Neo4j.
        - [ ] Generate embeddings for each name/alias.
        - [ ] Store the embeddings and metadata (e.g., `{name: 'Ferrari', type: 'Constructor', id: 'ferrari'}`) in a local ChromaDB collection.
    - [ ] Create a tool function `find_entities(question: str) -> list` that queries ChromaDB to find graph entities mentioned in a question.

- [ ] **Graph Querying Tool (`src/tools/graph_querier.py`)**
    - [ ] Define a tool function `query_graph(cypher_query: str) -> list`.
    - [ ] This function should connect to Neo4j, execute the provided query, and return the results.
    - [ ] Implement robust error handling for cases where the Cypher query is invalid.

---

### Milestone 3: Developing the LangGraph Agent
*(Goal: Assemble the tools into a stateful agent that can answer a multi-hop question.)*

- [ ] **Agent Scaffolding (`src/agent/graph_agent.py`)**
    - [ ] Add `langchain`, `langchain-groq`, `langgraph` to `requirements.txt` and install.
    - [ ] Define the agent's state using a `TypedDict`. Include keys like `question`, `entities_found`, `cypher_query`, `query_result`, and `final_answer`.
    - [ ] Create the Python functions that will be the nodes in your LangGraph: `link_entities`, `generate_cypher`, `execute_query`, `synthesize_answer`.
    - [ ] Assemble the nodes into a computational graph using `langgraph.StateGraph`.

- [ ] **Text-to-Cypher Logic**
    - [ ] In the `generate_cypher` node, design a high-quality prompt for the Groq LLM.
    - [ ] The prompt should include the graph schema (node labels, properties, relationships), the user's question, the entities identified by the linker tool, and 2-3 few-shot examples.
    - [ ] Call the Groq API with the prompt and update the agent state with the generated Cypher query.

---

### Milestone 4: UI and End-to-End Integration
*(Goal: Create a user-facing chatbot and connect it to your agent.)*

- [ ] **Streamlit Application (`app.py`)**
    - [ ] Build the chatbot UI using `st.chat_message` and `st.chat_input`.
    - [ ] Store and manage the chat history in Streamlit's session state.
    - [ ] On user input, invoke the compiled LangGraph agent with the question.
    - [ ] (Optional but recommended) Implement streaming to show the agent's progress in the UI.
    - [ ] Display the agent's final answer in the chat.

- [ ] **Graph Visualization**
    - [ ] Add `streamlit-agraph` or a similar library to `requirements.txt`.
    - [ ] Modify the `execute_query` agent node to also return the nodes and edges that form the result subgraph.
    - [ ] In `app.py`, write a function to convert this subgraph data into the format required by the visualization library.
    - [ ] Render the interactive graph visualization below the natural language answer.