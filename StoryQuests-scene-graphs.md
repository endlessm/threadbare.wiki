Generated with `tools/show_quest_scene_graph.gd`.
StoryQuests as of main at [75e56b92d](https://github.com/endlessm/threadbare/commit/75e56b92d3b0ebbf1355a8a01d30b6ca6725f44b).

### After The Tremor

res://scenes/quests/story_quests/after_the_tremor/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["after_the_tremor_intro"]
  s2["sala"]
  s3["afuera"]
  s4["afuera_jugando"]
  s5["afuera_misterio"]
  s6["escuela"]
  s7["after_the_tremor_colegiocinematica"]
  s8["after_the_tremor_colegiojuego"]
  s9["colegiofinal"]
  s10["cinematicataller"]
  s11["minijuego2"]
  s12["cinematicacombate"]
  s13["after_the_tremor_combat"]
  s14["outro_1"]
  s15["outro_2"]
  s16["outro_3"]
  s17["Home Scene"]
  s0 --> s1
  s1 -->|"Cinematic"| s2
  s2 -->|"Cinematic"| s3
  s3 -->|"Cinematic"| s4
  s4 -->|"Cinematic"| s5
  s5 -->|"Cinematic"| s6
  s6 -->|"Cinematic"| s7
  s7 -->|"Cinematic"| s8
  s8 -->|"CollectibleItem"| s9
  s9 -->|"Cinematic"| s10
  s10 -->|"Cinematic"| s11
  s11 -->|"CollectibleItem"| s12
  s12 -->|"Cinematic"| s13
  s13 -->|"CollectibleItem"| s14
  s14 -->|"Cinematic"| s15
  s15 -->|"Cinematic"| s16
  s16 -->|"Cinematic"| s17
```

- Scripts that change scene in code, check by hand:
  - 2_colegiojuego/puzzlemanager.gd

### Evan and the Search for Champ

res://scenes/quests/story_quests/champ/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["champ_intro"]
  s2["champ_combat"]
  s3["champ_sequence_puzzle"]
  s4["champ_stealth"]
  s5["champ_outro"]
  s6["Home Scene"]
  s0 --> s1
  s1 -->|"Cinematic"| s2
  s2 -->|"CollectibleItem"| s3
  s3 -->|"CollectibleItem"| s4
  s4 -->|"CollectibleItem"| s5
  s4 -->|"CollectibleItem2"| s5
  s4 -->|"Teleporter"| s5
  s5 -->|"Cinematic"| s6
```

- Scripts that change scene in code, check by hand:
  - 3_stealth/champ_incomplete_character.gd

### El Abrigo

res://scenes/quests/story_quests/el_abrigo/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["el_abrigo_intro"]
  s2["el_abrigo_sequence_puzzle"]
  s3["el_abrigo_stealth1"]
  s4["el_abrigo_runner"]
  s5["el_abrigo_outro"]
  s6["Home Scene"]
  s0 --> s1
  s1 -->|"Cinematic"| s2
  s2 -->|"CollectibleItem"| s3
  s3 -->|"CollectibleItem"| s4
  s4 -->|"CollectibleItem"| s5
  s5 -->|"Cinematic"| s6
```

### El Hilo Que No Tejí ⚠️

res://scenes/quests/story_quests/el_hilo_que_no_teji/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["el_hilo_que_no_teji_intro"]
  s0 --> s1
```

- Ends: none, the quest never returns to the Home Scene
- Dead ends:
  - 0_intro/el_hilo_que_no_teji_intro.tscn
- Unreachable scenes:
  - 3_combat/3_combat_0/el_hilo_que_no_teji_combat_0.tscn (linked from 2_sequence_puzzle/el_hilo_que_no_teji_sequence_puzzle.tscn)
  - 3_combat/3_combat_1/el_hilo_que_no_teji_combat_1.tscn (linked from 3_combat/3_combat_0/el_hilo_que_no_teji_combat_0.tscn)
  - 3_combat/3_combat_2/el_hilo_que_no_teji_combat_2.tscn (linked from 3_combat/3_combat_1/el_hilo_que_no_teji_combat_1.tscn)
- Scripts that change scene in code, check by hand:
  - 0_intro/intro_components/IntroDirector.gd
  - 1_stealth/stealth_components/el_hilo_que_no_teji_stealth.gd
  - 3_combat/3_combat_2/combat_2_components/cinematica_final.gd
  - shared/scripts/el_hilo_que_no_teji_collectible.gd
  - shared/scripts/puente_caedizo.gd

### El Juguete Perdido ⚠️

res://scenes/quests/story_quests/el_juguete_perdido/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["intro"]
  s2["stealth"]
  s3["combat"]
  s4["sequence_puzzle"]
  s5["outro"]
  s6["Home Scene"]
  s0 --> s1
  s1 -->|"Cinematic"| s2
  s2 -->|"CollectibleItem"| s3
  s3 -->|"CollectibleItem"| s4
  s4 -->|"CollectibleItem"| s5
  s5 -->|"Cinematic"| s6
```

- Unreachable scenes:
  - 2_combat/components/fuego.tscn

### El ojo revelador

res://scenes/quests/story_quests/el_ojo_revelador/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["el_ojo_revelador_intro"]
  s2["el_ojo_revelador_stealth"]
  s3["el_ojo_revelador_combat"]
  s4["el_ojo_revelador_outro"]
  s5["Home Scene"]
  s0 --> s1
  s1 -->|"Cinematic"| s2
  s2 -->|"CollectibleItem"| s3
  s3 -->|"CollectibleItem"| s4
  s4 -->|"Cinematic"| s5
```

### Eldrune

res://scenes/quests/story_quests/eldrune/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["eldrune_intro"]
  s2["eldrune_stealth"]
  s3["eldrune_puzzle_2"]
  s4["eldrune_combat"]
  s5["eldrune_outro"]
  s6["Home Scene"]
  s0 --> s1
  s1 -->|"Cinematic"| s2
  s2 -->|"CollectibleItem"| s3
  s3 -->|"CollectibleItem"| s4
  s4 -->|"CollectibleItem"| s5
  s5 -->|"Cinematic"| s6
```

- Scripts that change scene in code, check by hand:
  - 1_stealth/stealth_components/eldrune_stealth_game_logic.gd

### Legend without name ⚠️

res://scenes/quests/story_quests/legends_without_name/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["legends_without_name_intro"]
  s2["legends_without_name_stealth"]
  s3["legends_without_name_combat"]
  s4["legends_without_name_stealth"]
  s0 --> s1
  s1 -->|"Cinematic"| s2
  s2 -->|"Teleporter"| s3
  s3 -->|"Teleporter"| s4
  s3 -->|"CollectibleItem"| s4
```

- Ends: none, the quest never returns to the Home Scene
- Dead ends:
  - 3_sokoban_ritual/legends_without_name_stealth.tscn
- Unreachable scenes:
  - 1_stealth/lampara_nvl_1Wlight.tscn
  - sequence_puzzle/legends_without_name_sequence_puzzle.tscn
- Scripts that change scene in code, check by hand:
  - 3_sokoban_ritual/legends_without_name_stealth.gd

### Renya: Beyond Sorrow

res://scenes/quests/story_quests/renya_beyond_sorrow/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["renya_intro"]
  s2["renya_combat_round_1"]
  s3["renya_combat_round_2"]
  s4["renya_combat_round_3"]
  s5["renya_sequence_puzzle"]
  s6["renya_beyond_sorrow_stealth"]
  s7["renya_beyond_sorrow_outro"]
  s8["Home Scene"]
  s0 --> s1
  s1 -->|"Cinematic"| s2
  s2 -->|"Teleporter"| s3
  s3 -->|"Teleporter"| s4
  s4 -->|"CollectibleItem"| s5
  s5 -->|"CollectibleItem"| s6
  s6 -->|"CollectibleItem"| s7
  s7 -->|"Cinematic"| s8
```

### Sueños nocturnos ⚠️

res://scenes/quests/story_quests/shjourney/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["IntroVideo"]
  s0 --> s1
```

- Ends: none, the quest never returns to the Home Scene
- Dead ends:
  - 0_IntroVideo/IntroVideo.tscn
- Unreachable scenes:
  - 3_shjourney_intro/Enemigos/Fantasma_SueñosNocturnos.tscn
  - 3_shjourney_intro/template_intro0.2.tscn (linked from 2_shjourney_intro/template_intro.tscn)
  - 4_Laberinto/Laberinto.tscn
  - 5_shjourney_sequence_puzzle/shjourney_sequence_components/shjourney_Guardian.tscn
  - 5_shjourney_sequence_puzzle/shjourney_sequence_puzzle.tscn (linked from 4_Laberinto/Laberinto.tscn)
  - 6_Espada/Espada.tscn (linked from 5_shjourney_sequence_puzzle/shjourney_sequence_puzzle.tscn)
  - 7_shjourney_combate/Combate.tscn
  - 8_shjourney_outro/Outro.tscn (linked from 7_shjourney_combate/Combate.tscn)
  - 9_shjourney_outro_2/Outro2.tscn
- Scripts that change scene in code, check by hand:
  - 0_IntroVideo/saltar_video.gd
  - 1_IntroAnimacion/saltar_escena.gd
  - 4_Laberinto/kaenamanto.gd

### Stella and the Missing Star

res://scenes/quests/story_quests/stella/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["stella_intro"]
  s2["stella_stealth"]
  s3["stella_combat"]
  s4["stella_sequence_puzzle"]
  s5["stella_outro"]
  s6["Home Scene"]
  s0 --> s1
  s1 -->|"Cinematic"| s2
  s2 -->|"CollectibleItem"| s3
  s3 -->|"CollectibleItem"| s4
  s4 -->|"CollectibleItem"| s5
  s5 -->|"Cinematic"| s6
```

### Nora and the Impossible Homework

res://scenes/quests/story_quests/verso/quest.tres

```mermaid
flowchart TD
  s0["Start"]
  s1["verso_intro"]
  s2["verso_combat"]
  s3["verso_stealth"]
  s4["verso_sequence_puzzle"]
  s5["verso_outro"]
  s6["Home Scene"]
  s0 --> s1
  s1 -->|"Cinematic"| s2
  s2 -->|"CollectibleItem"| s3
  s3 -->|"CollectibleItem"| s4
  s4 -->|"CollectibleItem"| s5
  s5 -->|"Cinematic"| s6
```