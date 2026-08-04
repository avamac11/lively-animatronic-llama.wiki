<img width="700" height="1000" alt="langgraph_admet_aop_notes" src="https://github.com/user-attachments/assets/c6094cdd-7e1a-4161-a13a-5ab67229642f" />


Three nodes
most probable AO find at end
find candidates - compounds associated with any key events
find average similarity next, prune losers, keep all tied nodes
similarity 0-1, label for key event
calculate total confidence

def ADMET_node (take in ademtstate)
   if state.MIE is none:
       first analysis
  else
      run ADMET on all candidates
      find most similar to target

def AOP_node(take state)
   if candidates is none and MIE is not none
         find all compounds associated into state.candidates

def AOPGuess[]
    if empty
    MIE
    + Candidates are similar molecules 
    + key events
When candidtaes none - generate new candidates
- when dict find highest average similarity

back to ADMET

Compounds with highest avg similarity stay for KEs

candidtaes map KEs to compounds

way to move between steps depends on current state

<img width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/77beaadf-7d11-4e6d-b751-6ba4803e9405" />

To fix the "Simplified Parsing" issue, you should use Structured Output. Instead of getting a raw string from the LLM and hoping it's just the MIE name, you define a Pydantic Model (a schema) and tell the LLM it must return data in that exact format.
Here is how to implement it:
1. Define the Schemas
At the top of your file, you would define what a "Candidate" or an "MIE result" looks like:
from pydantic import BaseModel, Field

class MIE_Result(BaseModel):
    mie_name: str = Field(description="The name of the Molecular Initiating Event")
    confidence: float = Field(description="Confidence score from 0 to 1")
    reasoning: str = Field(description="Brief explanation for this MIE")

class CandidateList(BaseModel):
    candidates: List[Dict[str, Any]] = Field(description="List of compounds with similarity and type")
2. Bind the Schema to the LLM
Instead of using llm.invoke, you create a "structured" version of the LLM for that specific task:
### Create an LLM that only speaks in MIE_Result format
structured_llm = llm.with_structured_output(MIE_Result)

### Now the response is a Python object, NOT a string
response = structured_llm.invoke([SystemMessage(content=prompt), HumanMessage(content=chemical)])

### Now you can access the data directly without parsing text!
state["MIE"] = response.mie_name 
state["confidence_score"] = response.confidence
Why this is better:
- No more regex or splitting strings: You don't have to worry about the LLM saying "Here is the result: Protein Binding". You get exactly "Protein Binding".
- Type Safety: You are guaranteed that confidence is a float and mie_name is a string.
- Consistency: The LLM is forced to follow the schema, which makes the expand_and_prune_node logic (like max(candidates)) actually work.

# IMPORTANT 
For similarity scoring in ADMET_node implement new skill to achieve this
How the Hybrid Workflow would look:
1. RDKit Skill: Calculates a hard Tanimoto Similarity score (Structural Similarity).
2. LLM Analyst: Reviews the ADMET profiles and assigns a Functional Similarity score (Property Similarity).
3. Orchestrator: Averages the two scores for a final "Confidence Score."


OUTPUT OF LANGGRAPH
Enter the name of the chemical: toluene
Starting workflow execution...
Processing chemical: toluene
Workflow completed!
Pathway length: 6
Final confidence score: 0.80
Termination reason: Adverse Outcome (AO) 'Tissue necrosis' has been reached, completing the AOP pathway.

=== AOP PATHWAY ===
1. Oxidative stress via metabolic activation [MIE] score=0.85
2. Increased production of reactive oxygen species [KE] score=0.9
3. Lipid peroxidation [KE] score=0.8
4. Mitochondrial dysfunction [KE] score=0.8
5. Cell death [KE] score=0.8
6. Tissue necrosis [AO] score=0.8

=== FINAL AO STATUS ===
Enter the name of the chemical: toluene
Starting workflow execution...
Processing chemical: toluene
Workflow completed!
Pathway length: 6
Final confidence score: 0.80
Termination reason: Adverse Outcome (AO) 'Tissue necrosis' has been reached, completing the AOP pathway.

=== AOP PATHWAY ===
1. Oxidative stress via metabolic activation [MIE] score=0.85
2. Increased production of reactive oxygen species [KE] score=0.9
3. Lipid peroxidation [KE] score=0.8
4. Mitochondrial dysfunction [KE] score=0.8
5. Cell death [KE] score=0.8
6. Tissue necrosis [AO] score=0.8

=== FINAL AO STATUS ===
Final confidence score: 0.80
Termination reason: Adverse Outcome (AO) 'Tissue necrosis' has been reached, completing the AOP pathway.
1. Oxidative stress via metabolic activation [MIE] score=0.85
2. Increased production of reactive oxygen species [KE] score=0.9
3. Lipid peroxidation [KE] score=0.8
4. Mitochondrial dysfunction [KE] score=0.8
5. Cell death [KE] score=0.8
6. Tissue necrosis [AO] score=0.8
AO reached: True
Termination reason: Adverse Outcome (AO) 'Tissue necrosis' has been reached, completing the AOP pathway.
Final event: Tissue necrosis
Final event type: AO



For aspirin new confidence scoring etc:
Processing chemical: aspirin

Workflow completed in 215.43 seconds!
Pathway length: 4
Final confidence score: 0.94
Uncertainty: 0.06
Decision risk: low
Termination reason: Adverse Outcome reached

=== AOP PATHWAY ===
1. COX-1/COX-2 Inhibition [MIE] score=0.95
2. Decreased Prostaglandin Synthesis [KE] score=0.98
3. Decreased gastric mucus production [KE] score=0.9
4. Gastric Ulceration [AO] score=0.95

=== CONFIDENCE BREAKDOWN ===
mie_foundation: 0.950
pathway_confidence: 0.940
similarity_consistency: 0.950
reasoning_quality: 0.950
pathway_length_penalty: 0.900
weights: {'mie_foundation': 0.3, 'pathway_confidence': 0.4, 'similarity_consistency': 0.15, 'reasoning_quality': 0.1, 'pathway_length': 0.05}

=== FINAL AO STATUS ===
AO reached: True
Next action: branch
Decision reason: The pathway for gastrointestinal irritation is now complete, reaching the Adverse Outcome of Gastric Ulceration. However, the target ADMET profile also contains a 'platelet_aggregation_inhibition' liability, necessitating a branch to address the remaining candidates.

=== ADMET PROPERTIES ===
molecular_weight: 180.16
logP: 1.19
h_bond_donors: 1
h_bond_acceptors: 4
solubility: moderate
Liabilities: gastrointestinal_irritation, platelet_aggregation_inhibition
Final event: Gastric Ulceration
Final event type: AO


### Daridorexant did not finish?
Processing chemical: daridorexant

Workflow completed in 19.93 seconds!
Pathway length: 0
Final confidence score: 0.00
Uncertainty: 0.00
Decision risk: medium
Termination reason: No candidates generated

=== AOP PATHWAY ===

=== CONFIDENCE BREAKDOWN ===

=== FINAL AO STATUS ===
AO reached: False
Next action: terminate
Decision reason: 

=== ADMET PROPERTIES ===
molecular_weight: 414.5
logP: 3.8
h_bond_donors: 1
h_bond_acceptors: 5
tpsa: 55.1
solubility: moderate
Liabilities: CYP3A4 substrate, Moderate lipophilicity


### Penicillin
Processing chemical: penicillin

Workflow completed in 424.94 seconds!
Pathway length: 6
Final confidence score: 0.91
Uncertainty: 0.09
Decision risk: low
Termination reason: The pathway has successfully reached a documented Adverse Outcome (Anaphylaxis) with high confidence and scientific consistency based on the provided AOP-Wiki evidence.

=== AOP PATHWAY ===
1. Haptenization of endogenous proteins [MIE] score=0.85
2. Increased presentation of hapten-protein complexes by MHC class II [KE] score=0.9
3. Activation of T-cells [KE] score=0.9
4. Production of IgE antibodies [KE] score=0.9
5. Degranulation of mast cells and basophils [KE] score=0.9
6. Anaphylaxis [AO] score=0.95

=== CONFIDENCE BREAKDOWN ===
mie_foundation: 0.850
pathway_confidence: 0.900
similarity_consistency: 1.000
reasoning_quality: 0.900
pathway_length_penalty: 1.000
weights: {'mie_foundation': 0.3, 'pathway_confidence': 0.4, 'similarity_consistency': 0.15, 'reasoning_quality': 0.1, 'pathway_length': 0.05}

=== FINAL AO STATUS ===
AO reached: True
Next action: terminate
Decision reason: The sequence from MIE (Haptenization) through the KEs (MHC presentation, T-cell activation, IgE production, and mast cell degranulation) to the AO (Anaphylaxis) is complete and logically consistent.

=== ADMET PROPERTIES ===
molecular_weight: 334.4
logP: -0.7
h_bond_donors: 2
h_bond_acceptors: 6
tpsa: 114.3
solubility: high
Liabilities: high_clearance, low_oral_bioavailability
Final event: Anaphylaxis
Final event type: AO

### Pinaverium Also no correct output
Processing chemical: pinaverium

Workflow completed in 18.47 seconds!
Pathway length: 0
Final confidence score: 0.00
Uncertainty: 0.00
Decision risk: medium
Termination reason: No candidates generated

=== AOP PATHWAY ===

=== CONFIDENCE BREAKDOWN ===

=== FINAL AO STATUS ===
AO reached: False
Next action: terminate
Decision reason: 

=== ADMET PROPERTIES ===
molecular_weight: 472.6
logP: 2.1
h_bond_donors: 0
h_bond_acceptors: 5
tpsa: 55.3
Liabilities: low_oral_bioavailability, poor_membrane_permeability