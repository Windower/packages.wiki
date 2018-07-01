Player skills can be indexed by skill id or skill name. <br>
Skills can also be indexed by skill category this will return a table containing the skills in the indexed category.  <br>
The table will be indexed by skill id. <br>

Magic, Combat, Puppet Skills
```lua
great_sword = player.skills["Great Sword"]
print(great_sword.level, great_sword.capped)
```

Crafting Skills
```lua
goldsmithing = player.skills.Goldsmithing
print(goldsmithing.level, goldsmithing.capped, goldsmithing.rank_id)
```

Index by category
```lua
combat_skills = player.skills.Combat
for id, skill in pairs(combat_skills) do
    print("Combat Skill: ", id, skill.level, skill.capped)
end
```