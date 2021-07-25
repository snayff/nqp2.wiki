# Adding New
To add a new event you need to add only 1 thing:
1. a json with the event's name in the `data/events` folder

## Parameters
Result keys:
1. `gold`
2. `rations`
3. `morale`
4. `charisma`
5. `leadership`
6. `injury` - requires a target.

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

# json Example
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