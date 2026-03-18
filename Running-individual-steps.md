### 1. Generating the domain descriptions, adapted instances, gold plans and translation examples

`python run_domain_setup.py -o [out_dir] --llm [llm]`

* `out_dir`: Path to the directory where all files for the specific domain are located 
* `llm`: Name of the LLM to use

<details>
   
   <summary>Additional optional arguments:</summary>
   
* `--llm-type`: type of the llm to use, e.g. 'openai_chat'; if not specified, it is determined based on the llm name (see utils.helpers.get_llm_type)
* `-d`: Path to the domain.pddl file. Defaults to domain.pddl in the folder specified by -o.
* `-i`: Path to the directory with the original instance pddl files. Defaults to utils.paths.ORIT_INST_FOLDER in the folder specified by -o
* `-n`: number of instances that should be preprocessed and selected; If not set, then all instances from -i directory that are solvable and fulfill the length criterium are selected
* `--len`: Select only instances for which the length of the optimal plan is within the specified limits (inclusive). Default is (2, 20)
* `--timeout`: Time (in sec) to let fast downward try to find an optimal gold plan. If no plan is found within this time limit the problem is treated as unsolvable, i.e. not considered. Default is 1200, i.e. 20 minutes. 
* `--overwrite`: Whether to re-run the adaption and plan generation for instances for which they already exist. Default is False
* `--desc`: Approach to create the precondition and effect descriptions: 'medium', 'long' or 'short'. Defaults to 'medium'. (see [here](https://github.com/coli-saar/autoplanbench/wiki/Generating-Natural-Language-Descriptions#composing-domain-descriptions-from-fragments) for mor details)
* `--to-text`: Type of few-shot examples to use for creating the natural language domain descriptions: 'extended', 'annotated', 'full', 'simple; Defaults to 'extended' (see [here](https://github.com/coli-saar/autoplanbench/wiki/Generating-Natural-Language-Descriptions#prompts-and-examples-for-generating-the-natural-language-fragments) for more details)

</details>

**Generate only domain descriptions and translation examples**<br>
Set `-n 0` in the command from above

**Generate adapted instances, gold plans and adapted gold plans based on existing domain description**<br>
`python run_instance_setup.py -o [out_dir]`

<details>
   
   <summary>Additional optional arguments:</summary>
   
* `-d`, `-n`, `--len`, `--timeout`, `--overwrite` as described above 
* `--nl`: Path to the file with the created NL descriptions. Defaults to domain_description.json in the folder specified by -o

</details>

**Notes on generated files** <br>
Running `run_instance_setup.py` or `run_domain_setup.py` (without -n 0) will create the following files and directories:
* adapted_instances: directory with the instances from orig_instances but with different object_names (e.g. 'a' becomes 'object_0' or becomes 'truck_0', etc.)
* orig_gold_plans: directory with plans generated for the original instances
* gold_plans: directory with plans with the adapted object names
* instance_object_mappings.json: json file with the mappings from original object names to adapted object names for all instances

### 2. Generate planning few-shot examples and configurations

**Generate few-shot examples and configurations**<br>

In order to generate the few-shot example files and configuration files for all approaches specified by utils.paths.APPROACHES the following command can be used:

`python run_setup_exp_files.py -d [domain_name] --ex-id [example_id] --llm [llm]`

* `domain_name`: name of the domain
* `example_id`: ID of instance that gets used as few-shot example and should be excluded from the experiment.
* `llm`:  name of the LLM to use for generating the thoughts and that is used as both the planning and nl-to-pddl translation LLM (to use two different models, the configuration files need to be created / changed manually)

<details>
   
   <summary>Additional optional arguments:</summary>
   
* `--configs`: whether the config files should be generated (or only few-shot examples); defaults to True
* `--dd`: name of the subdirectory with the data, i.e. where a directory with the domain name is located; defaults to utils.paths.DATA_DIR / [domain_name]; if set to [sub_dir_name] then the data to use should be utils.paths.DATA_DIR / [sub_dir_name] / [domain_name]
* `--thoughts`: Whether thoughts should be generated for react and cot examples. Otherwise only templates with placeholders for the thoughts are generated. Defaults to True
* `--rl`: Number of steps in the ReAct example. If not set or set to None then the specified example is not shortened. Otherwise the ReAct and CoT few-shot example is shortened to the last --rl steps. 
* `--react-exd`: Path to the file with the nl description of the example domain. Defaults to utils.paths.THOUGHT_GEN_EXAMPLE_DOMAIN
* `--react-exf`: Path to the file with the react interaction example. Defaults to utils.paths.THOUGHT_GEN_EXAMPLE_FILE.
* `--ms-i`: Max number of steps the planning LLM is allowed to predict in the interactive approaches; defaults to 24
* `--br-i`: Break limit for interactive approaches, i.e. if br-i consecutive predictions are not executable then stop; defaults to 5
* `--ms-ni`: Max number of steps the planning LLM is allowed to predict in the non-interactive approaches; defaults to 1
* `--br-ni`: Break limit for non-interactive approaches, i.e. if br-ni consecutive predictions are not executable then stop; defaults to 1
* `--enc`: Type of the encoding. Should be 'planbench' if LLM planning is run on the domain encodings from [PlanBench](https://github.com/karthikv792/LLMs-Planning/tree/main/plan-bench). Otherwise should be 'automatic'. Defaults to 'automatic'.


</details>

**Generating few-shot examples**<br>

In order to generate the few-shot examples for a specific domain and specific approach run:

`python llm_planning/create_few_shot_examples.py --dir [data_dir] --pref [prefixes] --version [approach]`

* `data_dir`: Path to the directory with the files of the specific domain
* `prefixes`: Tuple of the prefixes that should be added to the beginning of the input and output few-shot examples. First prefix is for the input and second one for the output. Is usually set to "('', '')" for the interactive approaches and "(['STATEMENT'], ['PLAN'])" for the non-interactive ones
* `approach`: The approach for which the few-shot examples get generated ('basic', 'act', 'cot', 'react' or 'state_reasoning')

<details>
   
   <summary>Additional optional arguments:</summary>
   
* `--ex-id`: The ID of the instance that should be converted into a few-shot example. If not set then all instances are converted into a few-shot example.
* `--enc` and `--rl` as above

</details>

**Note**: for the react and cot approach, this function only generates templates, i.e. with placeholders for the thoughts. In order to generate thoughts using an LLM and add them run the llm_planning/fill_thought_examples.py script

`python fill_though_examples.py --template [template] --nl-domain [nl_domain] --ex-domain [ex-domain] --ex-react [ex-react] --out [out] --llm [llm]`
* `template`: path to the template file generated by the create_few_shot_examples script
* `nl_domain`: path to the file with the natural language description of the domain for which the example is generated
* `ex-domain`: path to the file with the natural language description of the domain that is used as few-shot example for the thoughts generation
* `ex-react`: path to the few-shot example for the thoughts generation
* `out`: path to the output file for the react example, the path to the output file for the cot example is derived by replacing 'react' by 'cot'
* `llm`: the LLM got use for generating the thoughts

**Generate planning configurations**<br>

In order to generate the configuration files for all 5 implemented approaches for a specific domain the following command can be used:

`python configs/create_config.py -d [domain_name] --llm [llm]`

* `domain_name`: name of the domain
* `llm`: name of the LLM to use as both the planning and nl-to-pddl translation LLM (to use two different models, the configuration files need to be created / changed manually)

<details>
   
   <summary>Additional optional arguments:</summary>
   
* `--d-dir`: Path domain directory. Defaults to utils.paths.DATA_DIR/domain_name
* `--ex-id`: ID of instance that gets used as few-shot example and should be excluded from the experiment. If set to None, all instances from --d-dir/adapted_instances are included in the experiments. Defaults to None.
* `--enc`: Type of the encoding. Should be 'planbench' if LLM planning is run on the domain encodings from [PlanBench](https://github.com/karthikv792/LLMs-Planning/tree/main/plan-bench). Otherwise, should be 'automatic'. Defaults to 'automatic'.
* `--ms-i`, `--br-i`, `--ms-ni`, `--br-ni`, `--enc` as above

</details>

### 3. Running LLM planning

`python run_planning.py --config [config] --few-shot-id [example_id]`

* `config`: Path to the planning configuration file
* `example_id`: ID fo the few-shot example to use. Will be selected from the few-shot example directory of the specific approach; For example, if the approach is 'basic' and example_id is X then the few-shot example is read from the file DATA_DIR/domain_name/few_shot_examples_basic/basic_examples_instance-X.json

The format of the generated output files is explained in the [Wiki: Output File Format](https://github.com/minecraft-saar/autoplanbench/wiki/Output-File-(Log)-Format)


### 4. Evaluation
See the [Evaluation Readme](https://github.com/minecraft-saar/autoplanbench/wiki/Evaluation-Readme).


### 5. Generating and saving only NL descriptions

Functions to generate the NL domain description, NL descriptions of a specific PDDL problem or a plan

Run the domain setup as explained in the ReadMe then use the following functions to generate the NL descriptions: 

`python utils/run_save_descriptions.py --type domain --out [output_path] --d-nl [nl_domain] -t [template_file]`

`python utils/run_save_descriptions.py --type instance --out [output_path] --d-nl [nl_domain] -d [pddl_domain] --prob [pddl_problem] --plan [pddl_plan] --out-plan [output_path_plan]`

* `type`: "domain" if NL description for the domain and "instance" if the domain description for a problem (and plan) should be created
* `output_path`: path to the output file
* `nl_domain`: path to the .json file with the generated nl descriptions
* `template_file`: file to the jinja template for the domain description, defaults to _utils.paths.DOMAIN_DESCRIPTION_TEMPLATE_
* `pddl_domain`: path to the pddl domain file
* `pddl_problem`: path to the pddl problem file for which the NL descriptions is generated
* `pddl_plan`: optional; if provided also generates NL plan
* `output_path_plan`: path for output file if plan is converted


### 6. Additional Functionalities

**Saving the prompts separately**<br>
In order to save the P-LLM and T-LLM prompt for a specific problem instance in a separate file run: <br>
`python save_prompts.py --config [config] --few-shot-id [example_id] --pl-out --tr-out`<br>
where `config` and `few-shot-id` are as described above and `pl-out` and `tr_out` are the paths to the file where the P-LLM and the T-LLM prompt gets saved respectively.

Note that there is not target initial state (P-LLM) or target NL action (T-LLM) included at the end of the generated prompts as only the parts that are independent of the specific target problem are generated. 

**Continuing a previous interactive run**<br>

`python utils/run_replay_from_log --config [config_path] --steps [total_steps] --few-shot-id [few_shot_id] --log-file [log_file_previous_run] --new-log-dir [dir_for_new_log_file]`

* `config_path`: path to the config file that had been used for the original run (the specified task_ids will be ignored)
* `total_steps`: total number of steps; i.e. number of new steps to be run will be determined by total_steps - previously_run_steps
* `few_shot_id`: id of the few-shot example to use
* `log_file_previous_run`: path to the results file form the previous run that should be continued
* `dir_for_new_log_file`: path to the subdirectory of the OUTPUT_DIR where the new results file gets saved (overwrites the specified directory in the run_confing in the config file)

**Note:** the new log file will include everything from the previous log file except for the final information saved at the end of a run (i.e. success, number of tokens etc.). After the last entry (which should be a feedback from the simulator) the line shown below is added, then followed by all interaction logs from the P-LLM, T-LLM and simulator as usual. Note that the time and number of tokens only refers to the new time and tokens whereas the number of steps and step_reached_goal_first in the output take into account all (previous + new) steps

`{"continued": true, "max_steps": [max_number_of_new_steps], "break_limit": [original_break_limi], "date": [date_of_new_run]}`

# Batching

The **Basic** and **CoT** approach requires only a single call to the P-LLM. Therefore, the batch API from OpenAI can be used for generating plans. <br>
**Note**: in order to work, the implemented approach **requires that caching is used**!

`python run_batch_openai.py -m [mode] --config [config] --few-shot-id [few-shot-id]`

where:
* `mode`:
  * `'C'`: Creates the file with all inputs for the batch request 
  * `'S'`: Submits the batch request
  * `'R'`: Retrieves the results from running the batch API request
* `config`: path to the same configuration file that would be used for running the normal API (i.e. the same configs as described above)
* `few-shot-id`: id of the few-shot example 

The file with the outputs of the batch request will not be in the format required for the evaluation yet and additionally, it does not include any translations back from NL to PDDL. However, running the script with `-m 'R'` will not only download the responses but also saves all inputs + responses to the cache. The final output files can then be derived by running the plan generation in the usual way (i.e. as described above) because all responses will be retrieved from the cache. 

Pipeline for batching: 
1. `python run_batch_openai.py -m 'CS' --config [config_file] --few-shot-id [few-shot-id]`
2. `python run_batch_openai.py -m 'R' --config [config_file] --few-shot-id [few-shot-id]`
3. `python run_planning.py --config [config_file] --few-shot-id [few-shot-id]`

**Note**: it will take some time until the batch request is processed (at most 24 hours, often it takes less than 30 minutes for batches of 20 planning instances). Therefore, there should be some waiting time between step 1. and 2.
