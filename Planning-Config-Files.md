There are different ways to generate the config files for running the LLM planning. <br>
First, one of the two scripts below can be used to either set up the few-shot and config files or only the config files for different approaches. (See [Readme](https://github.com/minecraft-saar/autoplanbench#2-generate-planning-few-shot-examples-and-configurations) for more details on how to use them.)
* `python run_setup_exp_files.py -d [domain_name] --ex-id [example_id] --llm [llm]`
* `python configs/create_config.py -d [domain_name] --llm [llm]`

However, these scripts were originally created for the experiments for the AutoPlanBench paper and do not allow as much control over the configurations as writing the config files by hand. <br>
Below, the different parameters and currently supported values are described. <br>

## Parameters to specify in the config files

Overall structure
```
{
  "llm_config": dict,
  "task_nums": list,
  "domain_dir": str|path,
  "domain_file": str|path,
  "domain_nl_file": str|path,
  "instance_dir": str|path,
  "planning_approach": str|path,
  "encoding_type": str,
  "translation_neural": bool,
  "incremental": bool,
  "thoughts": bool,
  "positive_feedback": str,
  "negative_feedback": str,
  "subgoal_feedback": bool,
  "provide_state": bool,
  "not_finished_feedback": bool,
  "log_history": bool,
  "run_config": dict
}
```

**run_config**
```
"run_config": {
   "steps": int,
   "break_limit": None|int,
   "break_limit_reached_goal": None|int,
   "directory": str|path
}
```

* `steps`: if `incremental` then `steps` specifies the max. number of iterations, i.e. the max. number of predictions the model is allowed to make 
    * if set to null, then the maximum number of steps is individually set for each problem to 2 * len(optimal_plan). This requires that there is a directory `gold_plans` in the specified `domain_dir` that contains optimal plans for all test instances
* `break_limit`: 
    * if `incremental` is true planning is aborted if the planning LLM predicts break_limit non executable steps directly after each other (~ probably got stuck)
    * if not `incremental` then `break_limit defines` how often the model is prompted to retry the generation of the complete plan (feedback mechanism for complete plans is still work in progress)
* `break_limit_reached_goal`:
    * has no effect if `incremental` is False
    * if `incremental` is true, planning is aborted if the goal state is fulfilled in more than `break_limit_reached_goal` intermediate states without the model recognizing that it has reached the goal
* `directory`: name of the subdirectory of the OUTPUTDIR where all planning output files are saved; OUTPUTDIR is "output_files" and can be changed in utils.paths

**paths**
* `domain_dir`: path to the directory with all data for that specific domain (or experiment)
* `domain_file`: optional; path to the .pddl domain file; defaults to [domain_dir]/domain.pddl
* `domain_nl_file`: optional; path to the .json file with the NL domain encodings, defaults to [domain_dir]/domain_description.json
* `instance_dir`: optional; path to the folder where (at least) the instances that should be processed are located; defaults to [domain_dir]/INST_FOLDER, where INST_FOLDER is "adapted_instances" and can be changed in in utils.paths

**feedback/observations**<br>
This is only important for the incremental approaches as it defines what information is added to the context for the LLM after each action prediction.
* `positive_feedback`: 
    * (currently) supported values are 'full', 'success', 'next', (and 'pddl') (more can be added in create_complete_feedback function in planning_classes/planning_games.py 
    * "full": provides the full observation returned from environment as feedback if action was executable
    * "success": provides "Done." as feedback if executable
    * "next": provides "Next." as feedback if executable
    * "pddl": when running on PDDL input (other versions except for "full" are also possible then). provides "Action was successfully executed."
* `negative_feedback`: 
    * same options as for `positive_feedback`
    * "full": provides the full observation returned from environment as feedback if action was not executable
    * "success": provides "This does not work" as feedback if not executable
    * "next": provides "Next." as feedback if not executable
    * "pddl": when running on PDDL input (other versions except for "full" are also possible then). provides 'The action is not applicable in the current state.'
* `subgoal_feedback`: 
    * currently not yet supported (overwrite adapt the update_goal_progress method of the planning game class to enable it)
    * will be empty currently even if set to True
    * whether to include feedback about having reached a subgoal 
* `provide_state`: whether to provide the description of the current state as part of the feedback (i.e. after action execution if applicable)
* `not_finished_feedback`: 
    * if True: model gets feedback that / why goal is not reached yet when generating "You are finished" although not finished yet and can continue planning
    * if False: if model generates "You are finished" and goal is not satisfied then game ends as not successful

**others**
* `task_nums`: list with the IDs of all instances from the instance_dir on which planning should be run (if one ID is included several times, the LLM planning will be run several times on that instance as well)
   * all instance files in the instance_dir need to match the naming scheme: "instance-{ID}.pddl" and only the "ID" part of the file name should be entered in the task_nums list
* `planning_approach`: 
    * currently supported approaches are "basic", "act", "cot", "react", "state_reasoning" 
    * however, the exact planning approach used (i.e. the implementation) is actually based on the `incremental` and `thought` parameters and the `planning_approach` parameter is primarily used to select the correct version of the few-shot examples 
* `encoding_type`: 
    * optional, defaults to "automatic" 
    * usually set to the default value; can alternatively be set to "planbench" in order to work on the original files from Valmeekam et al. 2023 (due to small required implementation differences) 
* `translation_neural`: whether to use the LLM translation model (True) or another, rule based approach (False); 
    * rule based approach is not implemented currently; needs to overwrite text_to_plan method of the planning_game class
* `incremental`: whether to generate the instructions incrementally in interaction with the environmental feedback
* `thoughts`: whether the approach includes the generation of thoughts, i.e. whether the output includes thoughts that are separated from the actual instructions using the "think:" and "instruction:" separator tokens
* `log_history`: whether to log the history at each interaction step in a file './temp_history.txt'; is mostly meant for debugging and gets overwritten at each run(!), only used if incremental=True

### llm_config

Each "llm_config" dictionary needs to include both, the parameters for the LLM used for the planning ("plan") and the parameters for the LLM used for translating the output of the planning LLM to language accepted by the environment.


```
llm_config: {
   "plan": {
      "model_name": str,
      "model_path": str,
      "examples_chat": bool,
      "prompt_file": str,
      "examples_file": str,
      "temp": int,
      "max_tokens": int,
      "max_history": int,
      "caching": str|null
   },
   "translate": {
      ...
   }
}
```
* `model_name`: set to "openai_chat" for using OpenAI LLM models via their API
* `model_path`: name of the specific openai model to use 
* `examples_chat`: whether few-shot examples should be presented in chat form (True) or as part of the system prompt (False)
* `examples_file`: 
    * leave out for the plan model 
    * path to the .json file with few-shot examples for the translation model (examples for planning model are passed separately)
* `prompt_file`: a jinja template for the prompt
* `temp`: temperature for generation
* `max_tokens`: 
    * maximum number of generated tokens
    * if number of tokens should not be limited then st to null
* `max_history`: 
    * the number of last interactions to keep in the dialogue history
    * should be 0 if model_name == 'openai_comp'
    * one interaction consists of a user message + model output
    * e.g. if max_history == 4 then the dialogue history includes the system prompt, all - if any - few-shot examples and the last 4 user messages + responses
    * f the complete history should be kept, it should be set to null
* `caching`: (see below)
    * if set to null then no caching will be used
    * if not set or set to "default" then the cache will be created/used in the CACHE_DIR/[model_name]_[model_path] directory
    * if set to some other string "XYZ" then the cache will be created/used in the CACHE_DIR/XYZ//[model_name]_[model_path] directory
* `seed`: set a seed value (does not guarantee deterministic outputs for openai models: [https://platform.openai.com/docs/api-reference/chat/create](https://platform.openai.com/docs/api-reference/chat/create)

**Caching**<br>
If caching is not set to null and if the temperature is set to 0, a cache database will be created for each type of LLM model (i.e. separate ones for gpt-4, gpt-3.5-turbo, ...). Each time that one of the LLMs is prompted to generate a response, it gets first checked whether the model input (i.e. the system prompt + history + current message) has already been saved in the database. If yes, the previously generated response is retrieved instead of generating a new response. If not, the LLM generates a response that gets than saved in the database.


**Support for other LLM models not from OpenAI**<br> 
The code base contains also code for hugging-face models, in particular for 'vicuna' (see model_classes/vicuna_models.py(https://github.com/minecraft-saar/autoplanbench/blob/main/model_classes/vicuna_models.py)). However, this code was not tested thoroughly and might require revisions or revising other parts of the code to deal effectively with the other model types and current versions of the required libraries. See [here](https://github.com/minecraft-saar/autoplanbench/wiki/Adding-support-for-additional-LLM-types) for an explanation about how to add support for other models.  

In order to use a model from hugging face, the path to the model should be specified as the `model_path` parameter. For the `model_name`, currently only 'vicuna' or 'vicuna-x-gpt' will be accepted by the create_llm_model function in model_classes/planning_game_models.py

The following parameters can be added for these models to the config:
* `cuda_n`: id of the gpu to use
* `load_method`: '8bit' or '4bit' for applying compression for the inference; everything else will lead to loading the model as usual


## Example Config Files

### Example Config File for non-interactive Approaches
```
{
  "llm_config": {
    "plan": {"model_name": "openai_chat",
            "model_path": "gpt-4",
            "examples_chat": false,
            "prompt_file": "./llm_planning/prompt_templates/planning_template_non_interactive.txt",
            "temp": 0,
            "max_tokens": 256,
            "max_history": 5,
            "caching": "default"},
    "translate": {"model_name": "openai_chat",
                  "model_path": "gpt-4",
                  "examples_chat": false,
                  "prompt_file": "./llm_planning/prompt_templates/translation_template.txt",
                  "examples_file": "./data/blocksworld/translation_examples.json",
                  "temp": 0,
                  "max_tokens": 256,
                  "max_history": 0,
                  "caching": "default"}},
  "task_nums": [2, 3, 4, 5, 6],
  "domain_dir": "./data/blocksworld_demo",
  "domain_file": "./data/blocksworld/domain.pddl",
  "domain_nl_file": "./data/blocksworld_demo/domain_description.json",
  "instance_dir": "./data/blocksworld_demo/adapted_instances",
  "planning_approach": "simple",
  "translation_neural": true,
  "incremental": true,
  "positive_feedback": "full",
  "negative_feedback": "full",
  "subgoal_feedback": false,
  "provide_state": false,
  "not_finished_feedback": true,
  "log_history": false,
  "run_config": {"steps": 20,
                "break_limit": 5,
                "directory": "blocksworld_demo_incremental_1_shot"}
}
```

### Example Config file for interactive approaches
```
{
  "llm_config": {
    "plan": {"model_name": "openai_chat",
            "model_path": "gpt-4",
            "examples_chat": false,
            "prompt_file": "./llm_planning/prompt_templates/planning_template_non_interactive.txt",
            "temp": 0,
            "max_tokens": 256,
            "max_history": 5,
            "caching": "default"},
    "translate": {"model_name": "openai_chat",
                  "model_path": "gpt-4",
                  "examples_chat": false,
                  "prompt_file": "./llm_planning/prompt_templates/translation_template.txt",
                  "examples_file": "./data/blocksworld/translation_examples.json",
                  "temp": 0,
                  "max_tokens": 256,
                  "max_history": 0,
                  "caching": "default"}},
  "task_nums": [2],
  "domain_dir": "./data/blocksworld_demo",
  "domain_file": "./data/blocksworld/domain.pddl",
  "domain_nl_file": "./data/blocksworld_demo/domain_description.json",
  "instance_dir": "./data/blocksworld_demo/adapted_instances",
  "planning_approach": "simple",
  "encoding_type": "automatic",
  "translation_neural": true,
  "incremental": true,
  "positive_feedback": "full",
  "negative_feedback": "full",
  "subgoal_feedback": false,
  "provide_state": false,
  "not_finished_feedback": true,
  "log_history": false,
  "run_config": {"steps": 20,
                "break_limit": 5,
                "directory": "blocksworld_demo_incremental_1_shot"}
}
```