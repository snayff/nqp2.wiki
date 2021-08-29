# Adding New
To add a new event you need to add only 1 thing:
1. a json with the event's name in the `data/events` folder

# json Explained
```
{
    "type": "test",  # str, used as an identifier.
    "description": "this is happening.",  # str
    "conditions": [],  # work in progress!
    "level_available": 1,  # int, determines on what level the event can occur. Likely to be moved into conditions.
    "tier": 1,  # int, the rarity of the event. Tier 1 is most likely. 
    "resources": [  # list of str, used to preload resources used within the event.  
        "existing_unit:random1",  # str, resource key : resource instance identifier.
        ],
    "options": [  # list of dicts, used to offer options to the player. 
        {
            "text": "this is the first choice",  # str, the flavour text shown to the player.
            "result": [  # list of strs, determines the results if picked. 
                "injury:2@random1"  # str, result key : result value @ target. The @ and target are only required for some result key's.
            ],
            "displayed_result": "+injury"  # str, information given to the player about the outcome of the decision. 
        }
    ]
}
```


## Parameters

### Conditions:

_Syntax is key:value@target_

| Key | Value |  Target | Example |
| -----| ------ | ---- |------- |
| `flag` | [any] |  | `flag:camp_party_unlocked` |


### Resources:

_Syntax is key:value_
**Note: Value is used to specify an ID for the resource. Any `str` (except "@" and ":") can be given and then used in the rest of the event as an ID.**

| Key | Value |  Qualifier | Example | Additional Notes &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp;|
| -----| ------ | ---- |------- | ---------- |
| `existing_unit` | [str] |  | `existing_unit:resource_1` | Creates a resource for a random, existing unit. |
| `new_specific_unit` | [str] | [unit_type] | `new_specific_unit:new_unit@pikeman` | Creates a resource for a new unit of the specified unit type. |
| `new_random_unit` | [str] | Optional[tier] | `new_random_unit:randomunit@1` | Creates a resource for a new random unit from the player's allies, within the given tier. If no tier is specified then all tiers are used. |


### Results:

_Syntax is key:value@target_

| Key | Value |  Target | Example | Additional Notes |
| -----| ------ | ---- |------- | ------ |
| `gold` | [int] |  | `gold:10` | |
| `rations` | [int] |  | `rations:10` | |
| `morale` | [int] |  | `morale:10` | |
| `charisma` | [int] |  | `charisma:10` | |
| `leadership` | [int] |  | `leadership:10` | |
| `injury` | [int] |  [resource_id] | `injury:1@resource_1` | |
| `unlock_event` | [event_type] |  | `unlock_event:camp_party` | This adds the given event to the list of prioritised events and adds a flag `[event_type]_unlocked`. |
| `add_unit_resource` | [resource_id] |  | `random_unit:resource_1` | Resource specified must be a new unit. |
| `add_specific_unit` | [unit_type] |  | `specific_unit:pikeman` | |


## json Example
```
{
    "type": "test",
    "description": "this is what will show and will describe what is happening.",
    "conditions": [],
    "level_available": 1,
    "tier": 1,
    "resources": [
        "existing_unit:random1",
        "existing_unit:random2"
        ],
    "options": [
        {
            "text": "this is the first choice",
            "result": [
                "injury:2@random1"
            ],
            "displayed_result": "+injury"
        },
        {
            "text": "this is the second choice",
            "result": [
                "gold:-10"
            ],
            "displayed_result": "-gold"
        },
        {
            "text": "this is the third choice",
            "result": [
                "gold:100"
                ],
            "displayed_result": "+gold"
        }
    ]
}
```