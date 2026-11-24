Generated with `tools/show_quest_scene_graph.gd`.
LoreQuests as of main at [75e56b92d](https://github.com/endlessm/threadbare/commit/75e56b92d3b0ebbf1355a8a01d30b6ca6725f44b).

### Tutorial

res://scenes/quests/lore_quests/quest_000/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["tutorial_ruined_village"]
  s2["tutorial_stealth"]
  s3["tutorial_sequence_puzzle"]
  s4["tutorial_ink_combat"]
  s5["tutorial_void_runner"]
  s6["tutorial_grappling"]
  s7["Home Scene"]
  s0 --> s1
  s1 -->|"Teleporter"| s2
  s2 -->|"MemoryThread"| s3
  s3 -->|"Teleporter"| s4
  s4 -->|"Teleporter"| s5
  s5 -->|"SpiritThread"| s6
  s6 -->|"ImaginationThread"| s7
```

### The Musician's Quest

res://scenes/quests/lore_quests/quest_001/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["music_puzzle"]
  s2["ink_combat_round_2"]
  s3["ink_combat_round_3"]
  s4["stealth_level"]
  s5["closing_transition"]
  s6["Home Scene"]
  s0 --> s1
  s1 -->|"CollectibleItem"| s2
  s2 -->|"Teleporter"| s3
  s3 -->|"CollectibleItem"| s4
  s4 -->|"CollectibleItem"| s5
  s5 -->|"ClosingTransitionCinematic"| s6
```

### The Void

res://scenes/quests/lore_quests/quest_002/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["void_runner"]
  s2["grappling_hook_start"]
  s3["void_grappling"]
  s4["grappling_hook_pins"]
  s5["void_grappling_round_2"]
  s6["grappling_hook_needles"]
  s7["closing_transition"]
  s8["grappling_hook_powerup"]
  s9["Home Scene"]
  s0 --> s1
  s1 -->|"CollectibleItem"| s2
  s2 -->|"CollectibleItem"| s3
  s2 -->|"Teleporter"| s4
  s3 -->|"Teleporter"| s5
  s4 -->|"TeleporterNext"| s6
  s5 -->|"Teleporter"| s7
  s6 -->|"TeleporterNext"| s8
  s6 -->|"TeleporterBack"| s4
  s7 -->|"Cinematic"| s9
  s8 -->|"Teleporter"| s2
```

### Mythical Meadows ⚠️

res://scenes/quests/lore_quests/quest_004/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["mythical_meadows"]
  s2["norias_workshop"]
  s0 --> s1
  s1 -->|"ToTaller"| s2
```

- Ends: none, the quest never returns to the Home Scene
- Dead ends:
  - 01_dream_threshold/norias_workshop.tscn
- Unreachable scenes:
  - 01_dream_threshold/the_golden_meadow.tscn
  - 02_caretaker_of_growth/house_with_legs2.tscn (linked from 02_caretaker_of_growth/house_with_legs.tscn)
  - 02_caretaker_of_growth/house_with_legs3.tscn (linked from 02_caretaker_of_growth/house_with_legs2.tscn)
  - 03_the_fading_woman/the_forest_of_sorrows.tscn (linked from 02_caretaker_of_growth/house_with_legs3.tscn)
  - 04_the_flower_and_the_escape/night_valley.tscn (linked from 03_the_fading_woman/the_forest_of_sorrows.tscn)
- Scripts that change scene in code, check by hand:
  - 03_the_fading_woman/void_fall_exit.gd
  - menhir/ability_exit.gd

### The Guarded Stones

res://scenes/quests/lore_quests/song_sanctuary_2/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["stealth_sequence_combo"]
  s2["Home Scene"]
  s0 --> s1
  s1 -->|"CollectibleItem"| s2
```

### Oops! All InkDrinkers

res://scenes/quests/lore_quests/song_sanctuary_3/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["ink_combat_round_4"]
  s2["ink_combat_round_5"]
  s3["ink_combat_round_6"]
  s4["Home Scene"]
  s0 --> s1
  s1 -->|"Teleporter"| s2
  s2 -->|"Teleporter"| s3
  s3 -->|"CollectibleItem"| s4
```
