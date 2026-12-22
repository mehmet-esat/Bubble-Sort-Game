# Ball Sort Puzzle

A colour sorting puzzle for Android, made with Unity. Move the balls between the tubes until every tube holds a single colour.

**Status:** in development. It has not been released.

## Rules

- Tap a tube to select it, then tap another tube to move the top ball.
- A ball can go into an empty tube or onto a ball of the same colour.
- A tube holds four balls by default.
- The level is solved when every tube that is not empty is full and has one colour.

## Features

- 11 levels, stored as data files
- Undo, restart and an extra empty tube
- Level selection with saved progress
- A solver that checks whether a level can be solved
- An editor window that generates levels

## Requirements

- Unity 6.6 (6000.6.4f1)
- Android Build Support, to build for a phone

## Getting started

1. Clone the repository.
2. Open the folder in Unity Hub with the version above.
3. Open `Assets/Scenes/SampleScene.unity` and press Play.

## Architecture

The rules are plain C# and separate from what is drawn, so they can be tested without a scene.

| Path in `Assets/_Project` | Responsibility |
| --- | --- |
| `Scripts/Gameplay` | Board state, solver, tubes, balls and input |
| `Scripts/Core` | Game flow, loading levels and progress |
| `Scripts/Data` | Level and colour definitions |
| `Scripts/UI` | Main menu, level selection and completion panel |
| `Scripts/Editor` | Level generator and other editor tools |
| `Resources/Levels` | Level files |
| `Tests/EditMode` | Tests for the board, the solver and progress |

## Tests

In Unity, open **Window, General, Test Runner** and run the EditMode tests.

## Built with

Unity, C#, the Universal Render Pipeline and the Input System.
