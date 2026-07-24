Admet-ai is located in the venv directory within lively-llama. This directory contains all necessary python packages and installation from the original repo. The admet-ai-scoring skill was created to access and use these python files.

* This skill allows access to the admet-ai downloaded files in two main ways:
  * The first is wrapping the files for a more easy to use interface
  * The second is directly calling/importing the ADMETMODEL

mie-idenifier and secondary admet score can run in parallel, they do not depend on eachother but provide relevant information for the same step of the process