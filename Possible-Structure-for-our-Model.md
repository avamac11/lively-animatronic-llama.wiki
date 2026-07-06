## Ideas
From Purple: 
* Chemical Layer — Standardize the molecule, generate descriptors/fingerprints
* MIE Prediction Layer — QSAR or ML models (e.g., random forest, XGBoost, MLP) trained on ChEMBL data to predict likely molecular initiating events 1
* AOP Knowledge Graph Layer — Map predicted MIEs onto AOP-Wiki/AOP-DB entities 3
* Graph Reasoning Layer — Traverse the AOP network (MIE → Key Events → Adverse Outcomes) using graph analytics 2
* Explanation & Confidence Layer — Report ranked pathways with novelty detection and uncertainty scores 

A Proposed Path:
1. describe and analyze molecule, along with its environment
2. predict interactions
3. map interactions
4. estimate ADMET
5. AOP graph analysis
6. expand to AOP networks
7. Rank candidate AOs
8. Output explanation/possible outcomes

Use graph-based reasoning opposed to single linear pathways.


## Possible Challenges
* AOPs oftn qualitative, not quantitative
* Cross-species predictability not always correct
* AOP - Wiki is constantly changing
