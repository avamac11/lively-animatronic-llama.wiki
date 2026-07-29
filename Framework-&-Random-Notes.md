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

<img width="5712" height="3213" alt="image" src="https://github.com/user-attachments/assets/77beaadf-7d11-4e6d-b751-6ba4803e9405" />

