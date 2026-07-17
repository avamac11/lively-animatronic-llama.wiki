# LangChain
Connect LLM to own sources of data, reference own database
* Does so by storing information in a vector space
  * Question -> LLM -> vector database -> find correct vectors -> provide answer or take action
    * Data aware and agentic, take actions and reference data
* Involves personal information, company data, etc
### Three main concepts
* components
  * LLM wrappers, indexes, propmts
* Chains
  * assemble components to specific task
* Agents
  * allow LLM to interact with external APIs

# LangGraph 
Extension of LangChain, for more complex uses
* Nodes and edges, relationships and multi-agent framework
  * each node = task, edge = flow/execution
    * Nodes: start gather sources, scrape context, evaluate, extract facts, generate report, end
* Stategraph - store different information for all of workflow
  * output of LLM calls
* Implemented as a workflow, LLM Wiki would be a knowledge store
* The admet-ai skill I have already is a graphing neural network