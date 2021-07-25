# Adding New
To add a new commander you need to add 3 things:
1. a json with the commander's name in the `data/commanders` folder
2. a folder with the commander's name in the `assets/commanders` folder
3. 2 folders in the `assets/commanders/[commander's name]` folder; `icon` and `move`. 
    1. a 16x16 sprite in the `icon` folder.
    2. a set of 16x16 sprites, one for each sprite frame, in the `move` folder.  



# example json
```
{
    "type": "test",
    "description": "this is what will show and will describe what is happening.",
    "conditions": null,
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