## Overview

When you create a new StoryQuest from our template, it contains 3 threads (`CollectibleItem` nodes) that the player collects during your quest. But you may want to create a quest that only has 1 or 2 threads: perhaps you want to have a stealth challenge, a combat challenge, but no sequence challenge.

To do this, double-click your quest's `quest.tres` resource; then in the Inspector, change the `Threads to Collect` field:

<img width="376.5" height="455.5" alt="Godot FileSystem tab, with the ’quest.tres’ file inside ‘scenes/quests/story_quests/stella’ selected" src="https://github.com/user-attachments/assets/0961886b-d765-4378-b5e4-68234dfdce8c" /> <img width="330.5" height="450.5" alt="Godot Inspector tab for a Quest resource, with mouse cursor pointing at ‘Threads to Collect’" src="https://github.com/user-attachments/assets/01c5a8ed-6d0c-4dc1-9424-56cb842af70d" />

This tells the game how many slots to show in the top-right corner of the screen as the player plays your quest.

Now remove the challenge(s) you don't want and relink the scenes around them.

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

### Change the "Threads to Collect" field

- Open your quest's `quest.tres` file
- Change the `Threads to Collect` field to `2`
- Press <kbd>Ctrl + S</kbd>, or <kbd>⌘ + S</kbd> on macOS, to save your quest's `quest.tres`