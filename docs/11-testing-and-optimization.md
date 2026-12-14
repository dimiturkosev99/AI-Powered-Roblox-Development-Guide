# 11 - Testing and Optimization

**Goal:** Test your game systems systematically and keep your game running smoothly.
**Time:** About 45 minutes. **Level:** Intermediate.

> Labels: 📘 **Official**, 💡 **Recommendation**, ⚠️ **Check first**. See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. Why test?

Testing finds problems **before** players do. AI-generated code especially needs testing, because it can look correct and still fail.

## 2. Types of tests

| Test | What it checks | How |
|------|---------------|-----|
| **Happy path** | Normal use works | Play and do what a player should do |
| **Failure path** | Bad or unexpected use is handled | Try the wrong thing on purpose |
| **Multiplayer** | Works with more than one player | Use Studio's multi-player test options (⚠️ check the Studio docs: <https://create.roblox.com/docs/studio>) |
| **Device** | Works on phone, tablet, console, PC | Use Studio's device emulator if available; test on real devices when possible |
| **Regression** | Old features still work after a change | Re-run your checklist |

## 3. Write a test plan

Create a table in Obsidian (or use [prompts/08](../prompts/08-testing-game-systems.md) to have AI draft one):

| # | Test | Steps | Expected | Result |
|---|------|-------|----------|--------|
| 1 | Coin pickup | Touch coin | +1 Coin, coin disappears | |
| 2 | Double pickup | Touch coin twice quickly | Only +1 | |
| 3 | Leave and rejoin | Collect, leave, rejoin | Value follows your save rules | |
| 4 | Two players | Both touch same coin | Only one gets it | |
| 5 | Spam button | Click reward 20 times quickly | Cooldown stops extras | |

## 4. Example: a testable script

```lua
-- ServerScriptService/RoundTimer (Script)
-- Counts down a round and prints status; easy to observe in Output.
local ROUND_LENGTH = 30

local function runRound()
	for secondsLeft = ROUND_LENGTH, 1, -1 do
		if secondsLeft % 10 == 0 then
			print("Round time left:", secondsLeft)
		end
		task.wait(1)
	end
	print("Round over!")
end

runRound()
```

**Test:** Press Play; confirm 30, 20, 10 messages appear and then "Round over!". Change `ROUND_LENGTH` to 5 for quick tests, then restore it. 💡 Use named constants like this so you can adjust values easily.

## 5. Optimization basics

**Optimization** means making the game run faster and use less memory. 📘 Roblox's performance documentation is here: <https://create.roblox.com/docs/performance-optimization>. ⚠️ Specific limits and recommendations change; read the page for current guidance.

### 5.1 Measure first
💡 Do not guess. Use Studio's performance tools (such as the Developer Console, opened with **F9** during a test, and the MicroProfiler). ⚠️ Check the Studio and performance docs for current tool names and how to open them.

### 5.2 Common wins (recommendations)

| Area | Tip |
|------|-----|
| **Scripts** | Avoid unnecessary loops running every frame; use events instead of constantly checking |
| **Connections** | Disconnect event connections when objects are removed |
| **Parts** | Fewer parts and simpler meshes; anchor things that do not need physics |
| **Effects** | Use particles, lights, and transparency sparingly |
| **Memory** | Remove tables and references you no longer need (for example per-player data when they leave) |
| **Network** | Do not fire RemoteEvents every frame; send only what is needed |
| **Assets** | Use reasonably sized textures; reuse assets |

### 5.3 Example: use an event instead of a loop

**Slower approach:**

```lua
-- Checks every frame whether the door is touched. Wasteful.
while true do
	-- expensive check here
	task.wait()
end
```

**Better approach:**

```lua
-- Runs only when something touches the door.
local door = script.Parent
door.Touched:Connect(function(hit)
	print("Door touched by", hit.Name)
end)
```

### 5.4 Clean up per-player data

```lua
local Players = game:GetService("Players")
local playerData = {}

Players.PlayerAdded:Connect(function(player)
	playerData[player] = { coins = 0 }
end)

Players.PlayerRemoving:Connect(function(player)
	playerData[player] = nil -- avoids a slow memory build-up
end)
```

## 6. Saving data: test carefully

📘 Data saving uses `DataStoreService`: <https://create.roblox.com/docs/reference/engine/classes/DataStoreService>. ⚠️ Rules, limits, and testing settings (including how Studio access to data stores is allowed) change; read the current docs before you implement saving.

💡 Ask the AI for a data-saving design using the review prompt, and **test with throwaway data** first.

## 7. Using AI for testing

Use [prompts/08-testing-game-systems.md](../prompts/08-testing-game-systems.md) to generate test plans and edge cases. 💡 AI is good at suggesting "what could go wrong?", but you must run the tests.

## 8. Common mistakes and solutions

| Mistake | Fix |
|---------|-----|
| Only testing alone | Test with more than one player |
| Optimizing before it is slow | Measure first |
| Ignoring mobile | Test on a small screen and simple controls |
| Many tiny loops | Combine or replace with events |
| No cleanup | Remove per-player data on leaving |
| Testing with real data | Use test data until it is stable |

## 9. Practice

1. Write a five-row test plan for one feature.
2. Run it and record results.
3. Open the Developer Console during a test and look at the messages and performance info.

## 10. Official links

- Performance optimization: <https://create.roblox.com/docs/performance-optimization>
- Studio: <https://create.roblox.com/docs/studio>
- DataStoreService: <https://create.roblox.com/docs/reference/engine/classes/DataStoreService>

**Previous:** [10](10-debugging-and-code-review.md) · **Next:** [12 - Publishing Your Roblox Game](12-publishing-your-roblox-game.md)
