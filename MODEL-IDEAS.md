## Ideas
Purple: 
* MIE Prediction Layer — QSAR or ML models (e.g., random forest, XGBoost, MLP) trained on ChEMBL data to predict likely molecular initiating events 1

A Proposed Path:
1. describe and analyze molecule, along with its environment, input from user
2. predict interactions
3. map interactions onto graph
4. estimate ADMET
5. AOP graph analysis - MIE → Key Events → Adverse Outcomes
6. expand to AOP networks
7. Rank candidate AOs
8. Output explanation/possible outcomes/rank pathways

Use graph-based reasoning opposed to single linear pathways.

* **_Topological sorting_** - sorting based on dependencies, finds possible paths  
  * Possibly use to predict MIEs and pathways?


## Possible Challenges
* AOPs often qualitative, not quantitative
* Cross-species predictability not always correct
* AOP - Wiki is constantly changing
* User information vs data/web sources, discrepencies

## Papers/web sources
AOPs, Toxicology, and approaches for identifying AOPs: https://onlinelibrary.wiley.com/doi/full/10.1002/etc.4124?msockid=2ac46bcefaff60b220c37f23fb3b61b8

# Graph Neural Network (GNN)
Implement a GNN that the agents can pull information from, maybe this could be implemented with/as a wiki? Not entirely sure how that would look
* LLM Wiki will store all data from AOP wiki, ADMETAI, GNN outputs, markdown synthesis
* GNN can be used to expand the wiki, search the GNN when information is needed and store important details in the wiki
  * Wiki can capture unknown interactions and format it so that the GNN can use it 

GNN is already being used for the ADMET-AI, which is a skill I implemented in order to calculate ADMET scores

# How the current system operates for an example molecule, output directly from Gemma:
"Structure-Based Property Prediction: The admet-mie agent analyzed the SMILES string of Daridorexant. It looked for structural alerts (pharmacophores). For example, the combination of high lipophilicity ($\text{LogP} > 4$) and basic nitrogen atoms is a classic "hERG pharmacophore" that frequently leads to potassium channel blockade.
ADMET-AI Scoring: The agent utilized pretrained graph neural network models (from the admet-ai-scoring capability) to predict the probability of specific toxicities (hERG inhibition, DILI, CYP interactions) based on the molecule's topology.
Knowledge-Based Expansion: Once the MIEs (like hERG blockade) were predicted, the aop-expert agent used domain knowledge of toxicology to map those MIEs to known biological sequences. The path from hERG $\rightarrow$ QT Prolongation $\rightarrow$ Arrhythmia is a well-established toxicological paradigm applied here to Daridorexant."

# Implementation of GNN into existing framework

