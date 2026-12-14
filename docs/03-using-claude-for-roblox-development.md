# 03 - Using Claude for Roblox Development

**Goal:** Learn how to have productive conversations with Claude (or any AI chat assistant) to plan, code, and learn.
**Time:** About 30 minutes. **Level:** Beginner.

> Labels: 📘 **Official**, 💡 **Recommendation**, ⚠️ **Check first**. See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. Getting access

Claude is made by Anthropic. You can use it at <https://claude.ai>. ⚠️ Plans, features, and usage limits change; check the official site and Anthropic's documentation (<https://docs.claude.com>) for current details. Everything in this guide also works with other AI chat assistants.

## 2. What Claude is good for in a Roblox project

| Task | Example request |
|------|-----------------|
| Learning | "Explain the difference between a Script and a LocalScript." |
| Planning | "Break my obby idea into 10 small tasks." |
| Code drafts | "Write a Luau script for a checkpoint system." |
| Debugging | "Here is my error and script. What is wrong?" |
| Review | "Review this script for security and performance issues." |
| Documentation | "Turn these notes into a design document." |

## 3. The "context pack" habit

An AI cannot see your project. Start important chats by giving it a short **context pack**:

```text
Context:
- I am a beginner making a Roblox game in Roblox Studio.
- Game idea: a 3-stage obstacle course with checkpoints.
- Language: Luau.
- Explain things simply and tell me exactly where to place each script.
- If you are not sure about a Roblox API, say so instead of guessing.
```

💡 **Recommendation:** Save your context pack in a note (see [Guide 06](06-obsidian-for-game-documentation.md)) and paste it at the start of each new chat.

## 4. A step-by-step conversation

**Step 1 - Plan.**

```text
[context pack]
Break the game into small tasks I can build one at a time, starting with the
simplest. For each task, say what I will see working when it is done.
```

**Step 2 - Build one task.**

```text
Task 1: When a player touches a part named "Checkpoint1", save it as their
respawn point. Give me the full script, where to put it, and how to test it.
```

**Step 3 - Test in Studio.** Follow the AI's test steps. Watch **Output**.

**Step 4 - Report results.**

```text
I placed the script in ServerScriptService and pressed Play. Output shows:
"Workspace.Checkpoint1 is not a valid member of Workspace". Here is my script:
[paste script]
What is wrong, and how do I fix it?
```

**Step 5 - Understand.**

```text
Explain each line of the final script as if I am 12 years old.
```

## 5. Good habits

- 💡 **One feature per request.** Smaller requests give better, testable code.
- 💡 **Paste exact errors.** Copy from Output; do not paraphrase.
- 💡 **Ask for explanations.** "Why did you use `Touched`?" builds your skills.
- 💡 **Ask for uncertainty.** "Tell me which parts you are unsure about."
- 💡 **Verify names.** Check class, property, and method names in the engine reference: <https://create.roblox.com/docs/reference/engine>.
- 💡 **Keep chats focused.** Start a new chat for a new topic and re-paste your context pack.

## 6. Example: a coin collector, end to end

**Prompt:**

```text
[context pack]
Make a coin that gives the player 1 point. Requirements:
- Server-side score using a leaderstats folder with an IntValue named "Coins".
- The coin is a Part named "Coin" in Workspace.
- It disappears after touched, and only awards once.
Give two scripts if needed and say where each goes.
```

**A reasonable result to expect (test before trusting):**

```lua
-- ServerScriptService/Leaderboard (Script)
-- Creates a "Coins" stat for each player when they join.
local Players = game:GetService("Players")

Players.PlayerAdded:Connect(function(player)
	local leaderstats = Instance.new("Folder")
	leaderstats.Name = "leaderstats"
	leaderstats.Parent = player

	local coins = Instance.new("IntValue")
	coins.Name = "Coins"
	coins.Value = 0
	coins.Parent = leaderstats
end)
```

```lua
-- Workspace/Coin/CoinScript (Script, child of the Coin part)
local Players = game:GetService("Players")
local coin = script.Parent
local collected = false

coin.Touched:Connect(function(otherPart)
	if collected then return end

	local character = otherPart.Parent
	local player = Players:GetPlayerFromCharacter(character)
	if not player then return end

	collected = true
	player.leaderstats.Coins.Value += 1
	coin:Destroy()
end)
```

**Test:** Press Play, walk into the coin, and check the leaderboard at the top right of the screen.

## 7. Using AI responsibly

- 💡 Do not paste private data, passwords, or tokens.
- 💡 If AI-generated code uses a Roblox feature you do not recognize, look it up before using it.
- 📘 Follow Roblox's rules for what you publish. Start from <https://en.help.roblox.com/hc/en-us>.
- 💡 Be honest: if your game's code was AI-assisted, that is fine, but you remain responsible for it.

## 8. Common mistakes and solutions

| Mistake | Fix |
|---------|-----|
| "It gave me code but nothing happens" | Ask where to place it; check Output for errors; confirm names match the Explorer exactly |
| AI uses an object that does not exist in your game | Describe your Explorer tree in the prompt |
| Very long, tangled code | Ask for smaller modules, one task per response |
| AI changes working code unexpectedly | Say "Change only X. Keep everything else identical." |
| Answers get worse in long chats | Start a new chat with a fresh context pack |

## 9. Practice

1. Write your own context pack and save it in a text file.
2. Ask for a plan for a simple game, then build only Task 1.
3. Break something on purpose (rename the Part) and use the error to practice debugging with the AI.

## 10. Official links

- Claude: <https://claude.ai>
- Anthropic documentation: <https://docs.claude.com>
- Roblox engine reference: <https://create.roblox.com/docs/reference/engine>

**Previous:** [02](02-setting-up-roblox-studio.md) · **Next:** [04 - Using Roblox Studio with AI](04-using-roblox-studio-with-ai.md)
