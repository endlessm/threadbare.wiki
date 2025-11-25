Currently, the game assumes that all quests contain 3 threads (`CollectibleItem` nodes). But you may want to create a quest that only has 1 or 2 threads: perhaps you want to have a stealth challenge, a combat challenge, but no sequence challenge. We [plan to change the game to make this easier](https://github.com/endlessm/threadbare/issues/1234); in the meantime, you can work around this limitation by adding a line of code to your challenge's closing dialogue.

## Summary

In a dialogue file, you can award the player an extra thread, as if they had collected it, with a line like this:

```
do GameState.add_collected_item(InventoryItem.with_type(InventoryItem.ItemType.SPIRIT))
```

Place this in the outro dialogue of your quest.

## Step-by-step for a 2-thread quest

As an example, let's assume that you've duplicated our template, which has 3 challenges – stealth, combat, sequence_puzzle – each of which has a thread to collect when you complete the quest.

Suppose that you want to remove the sequence puzzle, so that your quest only has 2 challenges.

### Link the scenes to skip the sequence puzzle

- Open the challenge before the sequence puzzle: `2_combat/combat.tscn`. (You might have named it slightly differently.)
- Select the `CollectibleItem` node in that scene.
- Change the `Next Scene` property to point to the scene after the one you want to skip: in this example, it's `4_outro/outro.tscn`. (Again you might have named it slightly differently.)

This makes it so that when you complete the combat challenge, you are taken directly to the outro.

### Delete the sequence puzzle

Now that you've unlinked the puzzle from your quest, you can remove the entire `3_sequence_puzzle` folder from your quest folder.

### Award an extra thread in the closing dialogue

- Open your quest's outro scene
- Click the `Cinematic` node
- Click the `Dialogue` property to open it in the dialogue editor
- Somewhere in your dialogue (perhaps just after `~ start`), add the following line:
  ```
  do GameState.add_collected_item(InventoryItem.with_type(InventoryItem.ItemType.SPIRIT))
  ```
  When this line of dialogue is reached, the extra thread will be awarded, just as if it had been collected in the game.

## Going further

### 1-thread quest

If you want to have a quest where the player only collects 1 thread, you can award 2 items in the outro dialogue:

```
do GameState.add_collected_item(InventoryItem.with_type(InventoryItem.ItemType.IMAGINATION))
do GameState.add_collected_item(InventoryItem.with_type(InventoryItem.ItemType.SPIRIT))
```

### 0-thread quest

You can even award 3 threads in the outro dialogue!

```
do GameState.add_collected_item(InventoryItem.with_type(InventoryItem.ItemType.MEMORY))
do GameState.add_collected_item(InventoryItem.with_type(InventoryItem.ItemType.IMAGINATION))
do GameState.add_collected_item(InventoryItem.with_type(InventoryItem.ItemType.SPIRIT))
```

### Awarding the extra thread(s) somewhere else

If you prefer, you could award the extra threads in your intro scene's dialogue, or in the dialogue that plays after the player collects a different `CollectibleItem` in your quest. But don't award the extra thread in dialogue anywhere else in a scene: this doesn't work properly when the game is saved and loaded.