# Graph neural networks and transformers
GNN good at modeling molecular graphs, transformers good for global molecular patterns

### What is a Graph Neural Network?
Learning models designed to process graph-structured data that **capture RELATIONSHIPS, DEPENDENCIES, and INTERACTIONS**
* entities = nodes
* relationships = edges
* Each node has its own vector, and can learn info from surrounding nodes, and can update using neural network

Method agents can use to pull and store information, very good for evaluating relationships, which could be good for using new molecules.

Update continuously, learning model


## Graph Neural Network-Based Toxicity Prediction:
https://www.mdpi.com/2305-6304/13/11/953

This paper proposes a molecular toxicity framework using Graph Neural Networks.
* found GNN were more effective than traditional methods
* Integrates knowledge graphs with GNNs
* Uses the Tox21 dataset
 
### Heterogeneous Knowledge Graph (ToxKG)
* Layers biological data (genes, pathways, etc) on chemical structure to feed to GNN
* ToxKG 
  * extension of ComptoxAI made of PubChem, Reactome, ChEMBL
* By using genes and pathways, the model learns and incorporates into predictions
  * This could be beneficial to our AOP research, incorporate AOP pathways


## Deep Learning with Transformers
https://www.nature.com/articles/s41598-025-95720-5

Vision Transformer (ViT) for image data and Multilayer Perceptron (MLP) for numerical
* MLP - model relationships, input output and hidden layer(s)
* ViT - image recognition trained on large datasets
* Extract and integrate complex patterns from varying sources
* Each chemical 
  * 2D image, tabular properties, toxicity labels
### Key Takeaways
* combining images with descriptors improved toxicity prediction
* Best works on chemicals similar to its training data
* Best works for screening chemicals


## AI Revolution Toxicology
https://www.sciencedirect.com/science/article/pii/S0010482524016998

AI is useful in toxicology, but improvement is needed in data quality, validation, interpretability, and regulation
* AI enhances diagnostic accuracy with multimodal clinical data
* A model can be mechanistically unreliable even if it predicts well if it doesn't truly reflect the biology

Clinical toxicology seems to be where AI could prove most useful, decisions are time-sensitive and data-rich
* A cool application for AI - dynamic antidote testing, adaptive models could monitor function and adjust treatment
* Could be valuable where expert staff are scarce
* Public Health and Surveillance

Increasingly used to predict from molecular data


## In Silico Toxicology
Uses computation to predict whether chemicals are harmful

Toxicity prediction has moved from structure-activity relationships (QSAR) to methods like machine learning, AOPs, deep learning
* QSAR models still major foundation of the field
* Structural alerts flag toxicity, but are indicators, not predictors
* AOPs give the biological context to demonstrate prediction to application

Tools must be trained on unbiased data, validated, not a black box, and within its domain.

## Integrating QSAR Modelling and deep learning
https://www.nature.com/articles/s41573-023-00832-0

Quantitative structure-activity relationship modelling - used in computer aided drug design

Deep QSAR - applications involving deep learning and growth of databases
* SMILES, molecular graphs, 2D/3D structures, learned embeddings

New methods
* Reinforcement learning
* Quantum Computing

Key Takeaways
* New molecules must be similar to training data
* Traditional QSAR still matters
* Validation is a priority
* Generative modeling is being used to model new drugs with specific properties
* Do not want a black box model


# Major ideas/terms
## PBPK Models - predict ADMET using physiological and biochemical parameters
* Organized by physiologically relevant compartments, like organs or tissues, that are described by mass balance differential equations.
* Mechanistic and simulate different administration rates 

## Knowledge Graphs
Typically used for set data?
* Nodes, Edges, properties/labels
* Represent relationships from different sources, to integrate all data
