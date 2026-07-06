From Purple: 
* Chemical Layer — Standardize the molecule, generate descriptors/fingerprints
* MIE Prediction Layer — QSAR or ML models (e.g., random forest, XGBoost, MLP) trained on ChEMBL data to predict likely molecular initiating events 1
* AOP Knowledge Graph Layer — Map predicted MIEs onto AOP-Wiki/AOP-DB entities 3
* Graph Reasoning Layer — Traverse the AOP network (MIE → Key Events → Adverse Outcomes) using graph analytics 2
* Explanation & Confidence Layer — Report ranked pathways with novelty detection and uncertainty scores 