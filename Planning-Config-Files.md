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

**llm_config**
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

**run_config**
```
"run_config": {
   "steps": int,
   "break_limit": int,
   "directory": str|path
}
```

**paths**
* `domain_dir`:
* `domain_file`:
* `domain_nl_file`:
* `instance_dir`:

**feedback/observations**
* `positive_feedback`
* `negative_feedback`:
* `subgoal_feedback`: 
* `provide_state`: 
* `not_finished_feedback`:

**others**
* `task_nums`: 
* `planning_approach`
* `encoding_type`
* `log_history`:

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