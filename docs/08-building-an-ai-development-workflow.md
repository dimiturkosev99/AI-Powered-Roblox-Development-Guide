# 08 - Building an AI Development Workflow

**Goal:** Combine all the tools into a simple, repeatable routine you can follow every session.
**Time:** About 30 minutes. **Level:** Beginner to intermediate.

> Labels: 📘 **Official**, 💡 **Recommendation**, ⚠️ **Check first**. See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. The big picture

```text
Obsidian (plan & notes)
     │  context pack
     ▼
AI assistant (plan, draft, review)
     │  code / instructions
     ▼
Roblox Studio (build & test)      Blender (custom assets)
     │                                  │
     └──────────────┬───────────────────┘
                    ▼
        GitHub (backup notes & script text)
```

💡 **Recommendation:** This is a suggested workflow, not an official one. Adjust it to fit you.

## 2. The session routine

### Before you start (5 minutes)

1. Open your Obsidian vault.
2. Read your last journal entry and pick **one** task.
3. Update the **Context Pack** if anything changed.

### While you work (the build loop)

1. **Plan** the task in one or two sentences.
2. **Prompt** the AI with context pack + task (see [prompts/](../prompts/03-creating-luau-scripts.md)).
3. **Create a new script** in Studio and paste the code.
4. **Read** it. Ask for explanations of anything unclear.
5. **Test** with Play. Check Output.
6. **Fix** using the debugging prompt ([prompts/04](../prompts/04-debugging-scripts.md)).
7. **Review** with the review prompt ([prompts/07](../prompts/07-reviewing-code.md)).
8. **Save** in Studio and log the result in Obsidian.

### When you finish (5 minutes)

1. Write a short journal entry: done, learned, next.
2. Save your Studio place.
3. Copy script text or notes to your GitHub repository if you use one.

## 3. A worked example: adding checkpoints to an obby

| Step | Action |
|------|--------|
| 1 | Obsidian: write "Task: checkpoints for stages 1–3" in the journal |
| 2 | AI: ask for a design using the mechanics prompt ([prompts/02](../prompts/02-designing-game-mechanics.md)) |
| 3 | Studio: place three parts named `Checkpoint1`–`Checkpoint3` |
| 4 | AI: ask for a script using the Luau prompt ([prompts/03](../prompts/03-creating-luau-scripts.md)) |
| 5 | Studio: create a new Script, paste, Play, test touch order |
| 6 | AI: paste errors if any; fix |
| 7 | AI: ask for a code review |
| 8 | Obsidian: update Script Index; GitHub: upload the notes |

## 4. Version habits

- 💡 **Save milestones**: before a big change, use **File → Save As** (or Studio's version features, if available) to keep a working copy. ⚠️ Check Studio's current version history options in the docs: <https://create.roblox.com/docs/studio>.
- 💡 **Keep a "last working" copy** of any script before asking an AI to change it.
- 💡 **Name backups** with dates (for example `ObbyGame_2026-01-05`).

## 5. Task sizing

| Too big | Better |
|---------|--------|
| "Make the whole shop" | "Create a shop menu with 3 buttons that print the item name" |
| "Add saving" | "Save only the Coins value when the player leaves" |
| "Make it look good" | "Change the baseplate to grass and add 5 trees" |

💡 If a task takes more than about an hour, split it.

## 6. Working with a team

- 💡 Assign one owner per task.
- 💡 Use GitHub Issues for the task list.
- 💡 Share the Context Pack so everyone's AI prompts use the same rules.
- 📘 Use Studio's collaboration features for the place file: <https://create.roblox.com/docs/projects/collaboration>.
- 💡 Review each other's AI-generated code before merging it into the game.

## 7. Safety and quality gates

Before moving on from a feature, check:

- [ ] It works in Play mode.
- [ ] No red errors in Output.
- [ ] The server validates anything a client sends.
- [ ] I understand every line (or have asked for an explanation).
- [ ] It is noted in Obsidian.

## 8. Common mistakes and solutions

| Mistake | Fix |
|---------|-----|
| Skipping notes | Spend 5 minutes at the end of every session |
| Changing many things at once | One change, one test |
| Letting the AI rewrite working code | Say "Do not change anything else" |
| No backups | Save milestones and back up notes to GitHub |
| Burnout from huge scope | Ship a tiny version first, then add |

## 9. Practice

1. Run one full session using the routine above.
2. Write down how long each part took.
3. Adjust the routine to what felt slow or confusing.

**Previous:** [07](07-github-for-collaboration.md) · **Next:** [09 - AI Prompt Engineering](09-ai-prompt-engineering.md)
