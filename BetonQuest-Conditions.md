# npcdest_currentlocation

Format: npcdest_currentlocation <npcid> <loc#>

Returns true if NPC is at location.

## Example

conditions.yml
```yml
is_npc_home: npcdest_currentlocation 5 1
```

# npcdest_distancetolocation

Format: npcdest_distancetolocation <npcid> <loc#> <distance>

Returns true if NPC is less than distance blocks from loc.

## Example
conditions.yml
```yml
is_npc_near_home: npcdest_distancetolocation 5 1 15
```
