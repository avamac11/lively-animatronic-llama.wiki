# AI MODELS
## Devstral-small
### Detail
* good summary and detailed, organized results
* in depth analysis and reasoning is explained

### Result quality
* High quality, a bit lengthy sometimes
* Does not explain as much what things are, but allows for more results and better quality

### Comparisons
* Table formatting and compares every ADMET property
* Gave AOPS apply to both and specifically each chemical

This model ran significantly slower than Gemma, I let it run for 45mins before cancelling and testing Gemma.


## Gemma
### Detail
* Displays thinking and to do steps, nice visual while waiting for it to process
* Nice overall ADMET but no details unless prompted, then will display some more detail, but mostly how it correlates to AOPs
* Great AOP output, well formatted and easy to follow

### Result quality
* Good quality AOP results, ADMET score not as comprehensive
* Well formatted tables



### Comparisons
* Compares AOPs and select important ADMET properties. 

Did not finish To Do list until prompted, stopped halfway when asked to make a topological map.
Gemma can create a decent topological visual, however the visuals are not very in depth, and while it is the best visual, it is not very useful compared to the straight information.


## Olmo
### Detail
* straightforward, no further explanations
* not well formatted AOP, most concise

### Result quality
* hardest to read output
* Does everything it needs to and nothing more, a bit confusing and not as detailed as others
* does not communicate full result unless prompted

### Comparisons
* explains ADMET props so good for that
* not the best at comparing directly, but indirectly gives comparisons/ good and bad about different chemicals



# Summary
All models could successfully use the orchestrator agent to call two other agents and produce comprehensive output. Olmo performed the tasks the fastest, no by a considerable time, but also had the least detailed, most hard to read output. All models and agents relied on the pubchem database, seems most useful, also very important for converting chemical names to SMILES format. For the most detailed analysis, I believe devstral to be the best, however for only AOP research, if ADMET scores do not need as much detail, Gemma is a great option. Gemma is also the easiest to follow I'd say for anyone more unfamiliar with technical terms, which makes me think it may be good at generating visuals?

## Extra Notes
After adding aop prediction on top of mie and admet scores, models ran much slower. Then topological maps were added and models evennn slower than that. Not sure if runtime is that big of an issue.
* On devstral model runtimes were:
  * ADMET-mie tools 7min 29secs
  * Aop-expert 10min 39 secs
  * topological analysis got stuck in 


# GENERAL SYSTEM MODELS
## Testing molecules
I had success creating structured ADMET scores and AOPs. The topological maps have been created and are decent, but not where I think they could be. Mostly formatting details and loss of some information, but with some tweaks the performance has improved. 
* Testing on known molecules is very good, results make sense and are cohesive. 
* Currently trying to test on lesser known/ tested small drug-like molecules, this is hard because it is hard to know what these drugs are. 
  * Im curious to see how this system would work with a new molecule being researched, and if it could take in information about structure and chemistry to make a prediction and compare 
    * I think this may be out of the current scope, but is a goal I have in mind. I will likely have to broaden the agents/ add more for the orchestrator to use. The current agents always prompt for the SMILES format, which could be hard to provide/find for a new molecule.

# TESTING FULL ANALYSIS

## Gemma
Performed very well, I prefer to use this model so far, it is much better at visualizations.
* Markdown analysis is comprehensive generally equivalent to devstrals

## Devstral
Performed detailed analysis and good markdown summary, visualizations not on par with Gemma
* Had trouble creating a pdf as well
Very well put together comprehensive summary of results, formatted as a markdown file. 
Probably better for analysis? Not by a significant amount however
* Devstral has produced thought out analyses, but they are overly specific to a project. For example, it adds emojis, project timeline, achievements, etc
