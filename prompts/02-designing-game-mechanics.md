# Prompt: Designing Game Mechanics

Use this to define clear rules for one mechanic (coins, checkpoints, health, shop, rounds) **before** writing code.

**Related guides:** [08 Workflow](../docs/08-building-an-ai-development-workflow.md) · [04 Studio with AI](../docs/04-using-roblox-studio-with-ai.md)

---

## Template

```text
Context: Roblox Studio, Luau, beginner. My game: [one-sentence pitch].

Design the mechanic: [mechanic name, e.g. "checkpoint system"].

Please provide:
1. Purpose: why this mechanic exists for the player.
2. Rules: a numbered list of exact rules (when it triggers, what changes, limits).
3. Values to tune: a table of numbers I can adjust (name, default, meaning).
4. Edge cases: at least 8 situations that could break it (for example, a player
   leaves, two players trigger it at once, the player resets).
5. Server vs client: which part must run on the server and which can be on the client.
6. Objects needed in Roblox Studio and where they go in the Explorer.
7. How I will know it works (3-5 observable checks).

Do not write code yet. Keep rules simple enough for a beginner to implement.
```

## Example result shape (what a good answer looks like)

| Value | Default | Meaning |
|-------|---------|---------|
| `CHECKPOINT_COOLDOWN` | 0 | Seconds before a checkpoint can be re-triggered |
| `MAX_CHECKPOINTS` | 10 | Number of checkpoints in the course |

## Tips

- 💡 Ask: "Which rules are ambiguous? Ask me questions before finalizing."
- 💡 Balance values (prices, speed, damage) are guesses until you playtest. Change them after testing ([Guide 11](../docs/11-testing-and-optimization.md)).
- 💡 Save the final rules in your notes, then use [prompt 03](03-creating-luau-scripts.md) to write the code.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Rules are vague ("make it fun") | Ask for exact numbers and triggers |
| No edge cases | Ask for more, especially multiplayer ones |
