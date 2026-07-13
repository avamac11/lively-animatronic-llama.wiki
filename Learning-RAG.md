## Basic RAG
* uses vector space to map infor, feeds new info to this to match vectors to feed to LLM
* cant connect reasoning across documents
* function degrades after limited number of documents/information

When to use
* speed and cost priority
* direct facts
* standalone data

## GraphRAG
Uses graph structure for retrieval
* structural layer, sensemaking
* Uses LLM to extract chunks of entities (nodes), and relationships (edges)

When to use
* better for large numbers interconnecting documents
* connect facts, trace relationships
* Big-picture, summary
* Explainability

### How it works
Indexing and Query

