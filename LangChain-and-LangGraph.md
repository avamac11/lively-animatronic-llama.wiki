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
