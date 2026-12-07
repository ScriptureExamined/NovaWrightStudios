---
layout: post
title: "Save Systems That Don't Break Your Game"
date: 2026-12-07
author: Stan
categories: [Development]
published: true
excerpt: >
  A save system feels simple until you need to change something. Then it becomes the most fragile part of your codebase. Here's how to build one that holds up across versions, edge cases, and design changes you haven't made yet.
---

# Save Systems That Don't Break Your Game

## (The Architecture Decisions That Separate a Save System from a Time Bomb)

Every game needs a save system. Most developers build one early, ship it, and don't think about it again until the system breaks in a way that corrupts a player's progress or refuses to load a file from a previous version.

That second moment is the more interesting one to design for.

A save system that works in a build you made last Tuesday is not especially hard to write. A save system that continues to work across six months of design changes, engine upgrades, and feature additions is a different problem. And the gap between those two things is where most indie save systems quietly fail.

---

## Why Save Systems Break

The most common reason a save system breaks isn't a bug. It's a schema change.

Your first build serializes a player's position, their inventory, and the state of a few doors. Then you add a new item type. Then you refactor the inventory class. Then you rename a field. Then you remove a feature that turned out not to be fun. At some point, your serialized format and your current code have drifted far enough apart that old save files can't be read cleanly by the new version of the game.

This is not a hypothetical problem. It happens in every project that evolves, which is every project. The question is not whether your schema will change. It is whether your save system is built to survive that.

A second, related problem is partial state. Many save systems work correctly when the player saves in the middle of a normal play session. They break when the player saves in an edge case: mid-transition between two scenes, while an animation is playing, in the middle of a conversation, immediately after a death. The game state captured in those moments is often undefined enough that reloading it produces results the developer never tested.

---

## The Versioned Schema

The single most useful thing you can add to a save system is a version number stored with every save file.

It costs almost nothing at the start of a project: one additional field written alongside everything else. What it buys you is enormous. When the game loads a file, it reads the version number first and decides how to interpret everything that follows. An old file with version 1 is loaded differently than a new file with version 7. The gap between them can be bridged by a migration function.

A migration function does exactly one thing: it takes a save state from version N and produces the equivalent save state at version N+1. These functions chain. To load a version 3 file into a version 7 game, the system runs migrations 3→4, 4→5, 5→6, and 6→7 in sequence. Each migration is small and focused. The responsibility is split across the history of the project rather than piled into one complex loader.

This pattern scales. You can add a new migration every time you make a breaking change to the schema. Old files from the beginning of the project are still loadable at the end. And the migrations serve as a record of how the game's data model evolved, which is more useful than you might expect when you are trying to remember why a particular field exists.

---

## Separating What Gets Saved from How It Gets Saved

One of the more important architectural decisions in a save system is keeping the "what" separate from the "how."

The "what" is your game's state: the variables, flags, positions, and counters that define what has happened and where the player is. The "how" is the mechanism that turns that state into bytes and later reconstructs it. When these two concerns are mixed together, every change to the game's state model requires a corresponding change to the serialization logic, and those changes are easy to get out of sync.

A cleaner pattern is to define a save data class, or a set of them, that contains only the data you intend to persist. It is not a reference to your in-game objects. It is a snapshot of the values those objects hold. When saving, the game populates the save data class from the current state of the world. When loading, the game reads the save data class and applies its values to the world.

This separation also makes it much easier to test the save system in isolation. You can construct a save data class with known values, serialize it, deserialize it, and verify the result without running the full game. You can test migrations the same way. That kind of testability is rare in game systems and worth engineering for.

---

## Deciding What to Save

Not everything in your game's runtime state needs to be saved, but working out what to include is less obvious than it looks.

The obvious candidates are flags and choices: doors opened, items collected, quests completed. These are discrete state changes that need to be preserved across sessions.

The less obvious candidates are things that the game can reconstruct. If the player's health is always full at the start of a session, you don't need to save it. If enemy positions are always randomized on load, you don't need to save those either. Only saving what cannot be reconstructed keeps the save file smaller and the loading logic simpler.

The edge cases are the interesting ones. Physics objects that the player has moved. Environmental changes that happened as a consequence of player action. The state of an in-progress puzzle that the player was halfway through when they quit. These require a decision about whether to save the state directly or to save the event that caused it. Saving events is often more stable than saving state, because the same logic that produces the state at runtime will reproduce it correctly from the event history, even if the underlying data structures change.

---

## What This Means for Project Echo

Project Echo has a save problem that is more interesting than the average game, because the game has two simultaneous world states: Past and Present.

At any moment, every object in a Project Echo level exists in one of two configurations: its Past state or its Present state. The player can switch between them freely. A puzzle might require moving an object in the Past to unlock a path in the Present, so both states are actively relevant to the player's progress at the same time.

A naive save system would snapshot both complete states: every object's Past position, Present position, and current timeline. That works, but it's expensive and it doesn't survive schema changes well.

The approach I've settled on is to save **deltas relative to the level's default state**, separately for each timeline. Rather than recording every object's position, the save file records only the objects whose state differs from the initial design. If an object hasn't been moved, it isn't mentioned in the save file. When the level loads, it starts from the default configuration and applies the delta.

This keeps the save file compact. It also means the save system degrades gracefully when levels are updated: if an object was added or removed in a patch, the delta simply doesn't mention it, and the new default takes over for that object. It's not perfect, but it handles the common case cleanly and fails predictably in the uncommon ones.

The version migration approach applies here too. When the data model for a timeline delta changes, a migration function updates existing save files rather than rejecting them. So far, two migrations have been written and applied cleanly. That's the pattern working as intended.

---

## A Few Practical Notes

**Write a save-and-load integration test early.** It doesn't need to cover every case. It needs to cover the happy path and at least one edge case. Run it as part of your build process. A save system that breaks silently is worse than one that breaks loudly.

**Don't serialize runtime objects directly.** Classes that do work (MonoBehaviours, Components, entities with logic attached) are not stable save targets. Create dedicated data classes for persistence and copy values into them explicitly. The indirection pays for itself the first time you refactor a runtime class without touching the save format.

**Handle missing fields gracefully on load.** When deserializing, provide defaults for fields that don't exist in the loaded data. This is the minimum forward-compatibility measure. A new field added to the save schema shouldn't prevent old files from loading. It should simply use the default value for that field.

**Keep backup save slots.** Before overwriting a save file, write to a temporary file first. If the write succeeds, replace the main save with the temporary file. If the write fails partway through, the original save is still intact. This prevents the worst-case scenario: a crash during save that leaves the player with no valid file.

---

## Final Thought

A save system is easy to build once and hard to maintain over time. The investment in versioning, schema separation, and migration logic pays off slowly and prevents failures the player never sees, which makes it easy to skip.

**The save system that breaks your game will not break it on day one. It will break it six months later, in a player's most recent save file, after they have put forty hours into your game.**