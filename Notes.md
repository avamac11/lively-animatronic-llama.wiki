## ADMET TOXICOLOGY AGENT
* First skill was built around hard coding python admet scores in. This was effective, but scores were not fully accurate, relied on limited parameters, and often did not reflect the real ADMET ranking. 
* Created a new skill, originally trying to use an API to access admetSAR3.0, but there was no api so the suggested solution was to use the admet-ai and create a skill with that 
  * This method reflected more accurate, descriptive results
  * ADMET-AI is using python code to run/access models that use graph neural networks, pattern-matching 
    * similar to topological maps? edges, nodes, etc
* Now using API key to access AOP-WIKI, currently the api code is focused on MIES that apply to the admet-mie skill to convert between the two


Background in LangGraph
* how orchestration happens here, write rules to update

Questions
* langgraph or other things
* or opencode
* Workflow orchestrators
  * debug and robust