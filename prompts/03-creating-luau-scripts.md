# Prompt: Creating Luau Scripts

Use this to request a single, well-scoped script that you can test.

**Related guides:** [03 Using Claude](../docs/03-using-claude-for-roblox-development.md) · [04 Studio with AI](../docs/04-using-roblox-studio-with-ai.md) · [09 Prompt Engineering](../docs/09-ai-prompt-engineering.md)

---

## Template

```text
Context:
- Roblox Studio, Luau. I am a [beginner/intermediate].
- My Explorer structure:
  [paste or type the relevant part, e.g. Workspace > Checkpoints > Checkpoint1]
- Existing relevant scripts: [names and what they do, or "none"]

Task: [one feature, e.g. "save a player's checkpoint and respawn them there"]

Requirements:
- [requirement 1, e.g. "uses the part names Checkpoint1, Checkpoint2, ..."]
- [requirement 2]
- The server must validate anything a client sends.
- Clean up connections or data when players leave.

Output format:
1. Which objects to create, their exact names, and where they go.
2. Script type (Script, LocalScript, or ModuleScript) and location for each script.
3. The complete code with comments.
4. A numbered test plan including one failure test.
5. A list of anything you are unsure about (Roblox classes, properties, methods)
   marked "UNSURE" so I can check the documentation.

Do not change or rename anything not mentioned.
```

## Example (filled in)

```text
Context:
- Roblox Studio, Luau. I am a beginner.
- Explorer: Workspace > Checkpoints (Folder) > Checkpoint1, Checkpoint2 (Parts)

Task: When a player touches a checkpoint, remember it and respawn them there.

Requirements:
- Checkpoints must be touched in order (no skipping).
- Works for multiple players at the same time.
- Server-side only.
```

## Tips

- 💡 One task per prompt; test before asking for the next.
- 💡 After you get code, ask: "Explain each line simply."
- 💡 Verify names in the [engine reference](https://create.roblox.com/docs/reference/engine).

## Common mistakes

| Mistake | Fix |
|---------|-----|
| No Explorer structure given | Always include it |
| Code placed in the wrong script type | Ask for type and location every time |
| Hidden assumptions | Ask: "List your assumptions first." |
