The player library provides information about the player character.

```lua
local player = require('player')
```

> ❗ **Dependency Required**
>
> To use this library, you must include `player` in the `manifest.xml` file for your package:
> ```xml
> <dependency>player</dependency>
> ```

## Tables
The `player` table has the following entries:
* [**player.job_levels**](player.job_leves) : Job levels (table)
* [**player.skills**](player.skills) : Skill information (table)
* [**player.pos**](player.pos) : Character position information (table)
* [**player.model**](player.model) : Character Model information (table)
<br/><br/>
* **player.name** : character name
<br/><br/>
* **player.id** : character ID
* **player.index** : index in entities array
<br/><br/>
* **player.id** : character ID
* **player.index** : index in entities array
<br/><br/>
* **player.hp** : Current HP
* **player.hp_max** : Max hit point count
* **player.hp_percent** : Current HP percentage. 0 to 100
<br/><br/>
* **player.mp** : Current mana point count
* **player.mp_max** : Max MP
* **player.mp_percent** : Current MP percentage. 0 to 100
<br/><br/>
* **player.tp** : Current TP
<br/><br/>
* **player.main_job_id** : Current main job id
* **player.main_job_level** : Current main job level
* **player.sub_job_id** : Current sub job id
* **player.sub_job_level** : Current sub job level
* **player.superior_level** : Superior level
* **player.item_level** : Current Item level
* **player.exp** : Current experience
* **player.exp_required** : Required experience to next level
<br/><br/>
* **player.target_index** : Current target's index in entities array
* **player.movement_speed** : Current movement speed
* **player.animation_speed** : Current animation speed
<br/><br/>
* **player.title_id** : Current title's ID
* **player.nation_id** : Current Nation's ID
* **player.nation_rank** : Current rank in nation
* **player.nation_rank_points** : Current rank points in nation
* **player.home_point_zone_id** : Current home point zone ID
<br/><br/>