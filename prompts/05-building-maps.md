# Prompt: Building Maps

Use this to plan the layout and flow of a level before you place parts in Roblox Studio. AI cannot build the map for you, but it can help you design it.

**Related guides:** [02 Setting Up Studio](../docs/02-setting-up-roblox-studio.md) · [11 Testing and Optimization](../docs/11-testing-and-optimization.md)

---

## Template

```text
Context: I am a beginner making a Roblox game in Roblox Studio.
Game type: [e.g. obstacle course, tycoon, arena]
Theme and mood: [e.g. sunny floating islands, cartoon style]
Player count: [e.g. 1-12]
Target play time: [e.g. 5 minutes per run]

Please design a map layout:
1. A list of zones or stages in order, with a one-line description each.
2. For each zone: its purpose, key obstacles or features, and difficulty (1-5).
3. A simple top-down sketch in text (ASCII) showing how zones connect.
4. Approximate sizes in studs, and a note that these are starting guesses I
   must adjust by playtesting.
5. Player guidance: how players will know where to go (landmarks, colors, arrows).
6. Safety and fairness: avoid unfair deaths, give checkpoints, allow recovery.
7. Performance tips for building it (fewer parts, anchored parts, simple meshes).
8. A build checklist in the order I should place things in Studio.

Keep it achievable for a beginner in about [N] hours.
```

## Example ASCII sketch (what to expect)

```text
[Spawn] -> [Stage 1: Jumps] -> [Stage 2: Moving platforms] -> [Stage 3: Narrow path] -> [Finish]
              (Checkpoint1)          (Checkpoint2)                 (Checkpoint3)
```

## Build tips (recommendations)

- 💡 Block out the whole map with simple gray blocks first. Add decoration later.
- 💡 Playtest the blockout before decorating.
- 💡 Name and organize parts in Folders (`Stage1`, `Stage2`, ...).
- 💡 Anchor parts that do not need physics.
- ⚠️ Roblox has performance guidance for large builds: <https://create.roblox.com/docs/performance-optimization>.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Decorating before testing the layout | Playtest the blockout first |
| Jumps too hard or too easy | Test with real playtesters and adjust distances |
| Too many parts | Reuse, simplify, and test performance |
| Player gets lost | Add landmarks and clear paths |
