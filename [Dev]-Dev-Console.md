# Getting Started
To open or close the developer console use the back tick `.

# Commands
| Syntax | Example | Additional Notes |
| ----------- | ----------- | ------------ |
| event [event_type] | `event camp_party`| Load specified event. |
| godmode | `godmode` | Toggles godmode where player units take no damage and deal increased damage.|
| create_unit_jsons | `create_unit_jsons`| A template json is created for each unit, based on the folder names in the asset folder. |
| gallery | `gallery`| Load the unit gallery. |
| data_editor | `data_editor`| Load the data editor. |
| load_unit_csv | `load_unit_csv `| Load a csv named `units.csv` into the unit's json files, or creates new ones as appropriate. Does not handle `size`, `weight`, `gold_cost`, `default_behaviour` or `type`.|
| combat_result [result] | `combat_result win`| Expects "win" or "lose". Instantly ends the current combat with the given result. |

