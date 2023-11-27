## Prompts and Examples for Generating the natural language fragments 

### Initial part of the prompt
```
Your task is to generate templates for natural language descriptions for actions and predicates defined in the PDDL planning language. Tokens starting with '?' are variables and serve as placeholders. They should always be surrounded by curly brackets in your output. For actions, also include the type for each parameter in the brackets if this information is available.
Do not start your output with a capitalized word and do not include sentence final punctuation.
```

### Examples for Generating Predicates

```
Original: (OBJ ?obj)
Output: {?obj} is an object

Original: (planet ?ob)
Output: {?ob} is a planet

Original: (in ?obj ?loc)
Output: {?obj} is in {?loc}

Original: (in-cottage ?obj ?cott)
Output: {?obj} is in the cottage {?cott}

Original: (undertree ?obj)
Output: {?obj} is under the tree

Original: (handempty)
Output: the hand is empty

Original: (washing ?car)
Output: {?car} is being washed
```

### Generating Actions Examples: `--to-text=='simple'`

LLM generates the natural language description of the action only based on the action name and the parameters.

```
Original: action: grasp
parameters: (?obj ?obj2)
Output: grasp {box ?obj2} with {hand ?obj}

Original: action: RIDE-HORSE
parameters: (?h ?fl ?tl)
Output: ride {horse ?h} from {location ?fl} to {location ?tl}

Original: action: put-down
parameters: (?obj)
Output: put down {object ?obj}

Original: action: move
parameters: (?d ?o ?s)
Output: move {chair ?o} from {room ?s} to {room ?d}
```


### Generating Actions Examples: `--to-text=='extended'`

LLM generates the natural language description of the action based on the action name and the parameters and also based on the NL descriptions of the preconditions and effects.

```
Original: action: grasp
parameters: (?obj ?obj2)
preconditions of grasp: ?obj is a hand and ?obj2 is a box and ?obj is empty and ?obj2 is on the table
effects of grasp: it becomes true that ?obj2 is being held by ?obj and it is not the case anymore that ?obj is empty and ?obj2 is on the table
Output: grasp {box ?obj2} with {hand ?obj}

Original: action: RIDE-HORSE
parameters: (?h ?fl ?tl)
preconditions of RIDE-HORSE: ?h is a horse and ?fl is a location and ?tl is a location and ?h is at ?fl
effects of RIDE-HORSE: it becomes true that ?h is at ?tl and it is not the case anymore that ?h is at ?fl
Output: ride {horse ?h} from {location ?fl} to {location ?tl}

Original: action: put-down
parameters: (?obj)
preconditions of put-down: ?obj is an object and ?obj is being held
effects of put-down: it becomes true that ?obj is clear and hand is empty and ?obj is on the table and it is not the case anymore that ?obj is being held
Output: put down {object ?obj}

Original: action: move
parameters: (?d ?o ?s)
preconditions of move: ?d is a room and ?o is a chair and ?s is a room and ?o is in ?s
effects of move: it becomes true that ?o is in ?d and it is not the case anymore that ?o is in ?s
Output: move {chair ?o} from {room ?s} to {room ?d}
```

### Generating Actions Examples: `--to-text=='full'`

LLM generates the natural language description of the action based on the action name and the parameters, the NL descriptions of the preconditions and effects and also based on manually provided natural language descriptions.

This requires that each action in the domain.pddl file is annotated with a natural language description. Annotations need to be comments starting with 'NL' followed by the action name and the annotated description separated by ':'. For example:
````
;NL pick-up: pick up a block from the table 
(:action pick-up
  :parameters (?ob)
  :precondition (and (clear ?ob) (ontable ?ob) (handempty))
  :effect (and (holding ?ob) (not (clear ?ob)) (not (ontable ?ob))
               (not (handempty))))
```

```
Original: action: grasp
description: grasp a box with an empty hand
parameters: (?obj ?obj2)
preconditions of grasp: ?obj is a hand and ?obj2 is a box and ?obj is empty and ?obj2 is on the table
effects of grasp: it becomes true that ?obj2 is being held by ?obj and it is not the case anymore that ?obj is empty and ?obj2 is on the table
Output: grasp {box ?obj2} with {hand ?obj}

Original: action: RIDE-HORSE
description: ride a horse from one place to another place
parameters: (?h ?fl ?tl)
preconditions of RIDE-HORSE: ?h is a horse and ?fl is a location and ?tl is a location and ?h is at ?fl
effects of RIDE-HORSE: it becomes true that ?h is at ?tl and it is not the case anymore that ?h is at ?fl
Output: ride {horse ?h} from {location ?fl} to {location ?tl}

Original: action: put-down
description: put-down a block
parameters: (?obj)
preconditions of put-down: ?obj is an object and ?obj is being held
effects of put-down: it becomes true that ?obj is clear and hand is empty and ?obj is on the table and it is not the case anymore that ?obj is being held
Output: put down {object ?obj}

Original: action: move
description: move a chair from one room to another room
parameters: (?d ?o ?s)
preconditions of move: ?d is a room and ?o is a chair and ?s is a room and ?o is in ?s
effects of move: it becomes true that ?o is in ?d and it is not the case anymore that ?o is in ?s
Output: move {chair ?o} from {room ?s} to {room ?d}
```

### Generating Action Examples: `--to-text=='annotated'`

Exactly like the "full" version but without preconditions and effects

## Composing Domain Descriptions from Fragments

### `--desc=='long'`
Creates one sentence for all preconditions and one sentence for all effects per action.

"I can only [action_description] if [pos_precond_1] and [pos_precond_2] ... and not [neg_precond_1] and not ..."

"Once I [action_description], [add_effect_1] and [add_effect_2] and not [del_effect_1] anymore and not [del_effect_2] anymore ..."

### `--desc=='medium'`

Creates four sentences per action: two sentences for the preconditions, one for positive and one for negative, and two sentences for the effects, one for the add effects and one for the del effects.

"I can only [action_description] if it is the case that [pos_precond_1] and [pos_precond_2] and ..."
"I can only [action_description] if it is not the case that [neg_precond_1] and it is not the case that [neg_precond_2] and it is not the case that ..."

"Once I [action_description], it is the case that [add_effect_1] and [add_effect_2] and ..."
"Once I [action_description], it is not the case anymore that [del_effect_1] and it is not the case anymore that [del_effect_2] and ..."


### `--desc=='short'` 
Creates one sentence per preconditions and one sentence per effect for each action.
"I can only [action_description] if it is the case that [pos_precond_1]"
...
 "I can only [action_description] if it is not the case that [neg_precond_1]"
...
"Once I [action_description], it is the case that [add_effect_1]."
...
"Once I [action_description], it is not the case anymore that [del_effect_1]."
...
