# 06 - Obsidian for Game Documentation

**Goal:** Use Obsidian to keep your game design, prompts, and progress organized so your AI chats always have good context.
**Time:** About 30 minutes. **Level:** Beginner.

> Labels: 📘 **Official**, 💡 **Recommendation**, ⚠️ **Check first**. See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. What is Obsidian?

Obsidian is a note-taking app that stores your notes as plain **Markdown** files in a folder on your computer. The folder is called a **vault**.

- Site: <https://obsidian.md/>
- Official help: <https://obsidian.md/help>

⚠️ **Check first:** Pricing, licensing, and features change. See the official site for current terms.

Because notes are plain text files, they work well with AI chats (you can copy them) and with Git (see [Guide 07](07-github-for-collaboration.md)).

💡 **Recommendation:** Any note app works. If you prefer a different one, use the same structure below.

## 2. Create your vault

1. Install Obsidian from the official site.
2. Choose **Create new vault**.
3. Name it after your game, for example `My Obby Game Notes`.
4. Pick a folder location you will remember.

## 3. Suggested folder structure

```text
My Obby Game Notes/
├── 00 Overview/
│   ├── Game Pitch.md
│   └── Context Pack.md
├── 01 Design/
│   ├── Mechanics.md
│   └── Levels.md
├── 02 Scripts/
│   └── Script Index.md
├── 03 Assets/
│   └── Asset List.md
├── 04 Prompts/
│   └── Prompt Log.md
├── 05 Bugs and Tests/
│   ├── Bug List.md
│   └── Test Plan.md
└── 06 Journal/
    └── 2026-01-01.md
```

## 4. The most useful note: the Context Pack

Create `Context Pack.md` and keep it up to date. Paste it at the start of AI chats.

```markdown
# Context Pack

## Game
- Name: Sky Obby
- Genre: obstacle course (obby)
- Target players: beginners, short sessions

## Technical
- Language: Luau
- Tool: Roblox Studio
- Current structure:
  - ServerScriptService/Leaderboard
  - ServerScriptService/CheckpointManager
  - ReplicatedStorage/ClaimReward (RemoteEvent)

## Rules for the AI
- Explain simply and tell me where to put each script.
- If unsure about a Roblox API, say so.
- Change only what I ask.

## Current task
- Add stage 2 checkpoints.
```

## 5. Link notes together

In Obsidian, type `[[` to link to another note, for example `[[Mechanics]]`. Links make it easy to jump between your design, scripts, and bugs. 📘 See the official help for links and other features: <https://obsidian.md/help>.

## 6. Note templates you can copy

**Script note (`Script Index.md` entry):**

```markdown
## CheckpointManager
- Type: Script
- Location: ServerScriptService
- Purpose: Saves each player's last checkpoint
- Depends on: Checkpoint parts named Checkpoint1..N in Workspace
- Status: working
- Last tested: 2026-01-01
```

**Bug note (`Bug List.md` entry):**

```markdown
## Players respawn at the start after stage 2
- Expected: respawn at Checkpoint2
- Actual: respawn at Checkpoint1
- Error text: (paste Output)
- Tried: renamed parts, re-ran the script
- Status: open
```

**Prompt log entry (`Prompt Log.md`):**

```markdown
## 2026-01-01 - Checkpoint script
- Prompt: (paste)
- Result: worked after fixing part names
- Lesson: always tell the AI the exact part names
```

## 7. Using notes with AI

1. Copy your **Context Pack** into a new chat.
2. Add the **current task** and any **bug note**.
3. After the chat, paste the final working script's summary into your **Script Index**.

💡 **Recommendation:** Do not store passwords, tokens, or private data in your vault, especially if you plan to put it on GitHub.

## 8. Privacy note for GitHub users

If you put your vault in a Git repository, Obsidian creates a hidden `.obsidian` folder with your settings. 💡 Add `.obsidian/` to `.gitignore` (this repository already does) unless you want to share your settings.

## 9. Common mistakes and solutions

| Mistake | Fix |
|---------|-----|
| Notes become messy | Use the folder structure above and keep one idea per note |
| Context goes stale | Update `Context Pack.md` after every working change |
| Forgetting why a decision was made | Add a short "Why" line to design notes |
| Notes only on one computer | Back them up (see Guide 07) or use your own backup method |
| Sensitive data in notes | Keep secrets out of the vault entirely |

## 10. Practice

1. Create your vault and the folder structure.
2. Write your Context Pack.
3. Ask your AI: "Here is my Context Pack. What questions do you have before we plan the first feature?"

## 11. Official links

- Obsidian: <https://obsidian.md/>
- Obsidian help: <https://obsidian.md/help>

**Previous:** [05](05-blender-for-3d-assets.md) · **Next:** [07 - GitHub for Collaboration](07-github-for-collaboration.md)
