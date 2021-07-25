# Adding New
To add a new commander you need to add 3 things:
1. a json with the commander's name in the `data/commanders` folder
2. a folder with the commander's name in the `assets/commanders` folder
3. 2 folders in the `assets/commanders/[commander's name]` folder; `icon` and `move`. 
    1. a 16x16 sprite in the `icon` folder.
    2. a set of 16x16 sprites, one for each sprite frame, in the `move` folder.  

# json Explained
```
{
    "type": "isla",  # str, used as an identifier. Must be the same as the json file name and the relevant asset folder.  
    "name": "Isla",  # str, used as the display value of the commander in game
    "backstory": "Overthrowing...",  # str, story/setting 
    "charisma": 7,  # int
    "leadership": 6,  # int
    "morale": 1,  # int
    "gold": 300,  # int
    "rations": 1,  # int
    "allies": [  # list of str, specifies which units and skills the commander has access to. Must match a listed `home` in the unit jsons.
        "castle",
        "fortress"
    ],
    "starting_units": [  # list of str, specifies what units the commander starts with. Must match a listed `type` in the unit jsons.
        "spearman",
        "spearman",
        "guerrilla_fighter",
        "skirmisher"
    ]
}
```

# json Example
```
{
    "type": "isla",
    "name": "Isla",
    "backstory": "Overthrowing the patriarchy is her only desire.",
    "charisma": 7,
    "leadership": 6,
    "morale": 1,
    "gold": 300,
    "rations": 1,
    "allies": [
        "castle",
        "fortress"
    ],
    "starting_units": [
        "spearman",
        "spearman",
        "guerrilla_fighter",
        "skirmisher"
    ]
}
```

# Directory Examples
Asset folder:

![asset folder](https://i.imgur.com/H3Qb7yo.png)

Data Folder:

![data folder](https://i.imgur.com/hGGHh87.png)