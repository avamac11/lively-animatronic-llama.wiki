* How to install rdkit, pandas, etc without having opencode do it so its replicable
  * From cheminformatics: from rdkit import Chem
    from rdkit.Chem import Descriptors, AllChem, Draw, Lipinski, DataStructs
    from rdkit.Chem import rdMolDescriptors
    import pandas as pd
* ADMET properties has its own skill to be used in parallel with the cheminformatics, which handles descriptors, scoring, comparisons
* Topological mapping could be used to visualize our predicted pathways, or give options
* Creating agents for specific skills/tasks
* admet-scoring skill can always be updated with more properties to create more in depth analysis of molecules 
  * need to add license to the admet-scoring skill!!!!!
* Probably need to split skills over ~250 lines into multiple, or trim down (admet-score)
  * Progressive disclosure - gradually reveal information, showing only what is necessary at the time