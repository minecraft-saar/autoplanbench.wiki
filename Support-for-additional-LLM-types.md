## Adding additional LLM types

Currently, the code base supports OpenAI chat models in the first place but support for additional LLMs can be added by <br>

1. defining new sub-classes of the [abstract LLMModel class](https://github.com/minecraft-saar/autoplanbench/blob/main/model_classes/llm_models.py)
2. extending the create_llm_model function in [planning_game_models.py](https://github.com/minecraft-saar/autoplanbench/blob/main/model_classes/planning_game_models.py)

#### Defining a new class

The classes for the openai chat and completion models in [openai_models.py](https://github.com/minecraft-saar/autoplanbench/blob/main/model_classes/openai_models.py) illustrate how the class for an LLM to be used as P-LLM, T-LLM or for the NL description generation can look like <br>
Additionally, there is a class for vicuna-like models implemented. Note, that this class had been implemented at the very beginning of this project and was not updated anymore. It is mostly kept in the repository in order to serve as an example of how a class for an LLM from huggingface can look like but likely requires some updates before it can be used (e.g. adapt to newer package versions)

#### Extending create_llm_model

This function takes care of creating an object of the correct type of LLMModel sub-class given a name of the LLM model and a dictionary with parameters. This function is called at every place in the AutoPlanBench code where an object for an LLM needs to be created. Adding an if-else condition for the new LLM type makes this new LLM available for the complete code base. The new LLM class can then be used by specifying the corresponding model_name and model_path values in the configuration file. 

