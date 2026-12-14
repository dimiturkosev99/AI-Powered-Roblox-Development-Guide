# 04 - Using Roblox Studio with AI

**Goal:** Move AI-written code into Roblox Studio safely, test it, and keep control of your project.
**Time:** About 40 minutes. **Level:** Beginner.

> Labels: 📘 **Official**, 💡 **Recommendation**, ⚠️ **Check first**. See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. Two ways AI can help with Studio

1. **External assistant (this guide's main method):** You chat with an AI assistant in a browser or app, then copy code into Studio yourself.
2. **Built-in or integrated AI features:** Roblox may provide AI-assisted tools inside Studio. ⚠️ **Check first:** Available features, names, and rules change. Read the current official documentation before relying on any of them: <https://create.roblox.com/docs/studio>.

This guide does not describe specific built-in AI features, because they change and cannot be verified here. The workflow below works with any AI.

## 2. The safe copy-test loop

```text
Copy → Paste into a NEW script → Read → Play → Check Output → Keep or undo
```

1. **Create a new script** for each piece of AI code. Do not overwrite working scripts.
2. **Name it clearly**, for example `CoinCollector`.
3. **Read the code** before running. Ask the AI to explain anything unclear.
4. **Press Play** and watch **Output** (View → Output).
5. **Test the happy path and a failure path** (see [Guide 11](11-testing-and-optimization.md)).
6. **Save** only when it works. 💡 Keep the previous version until you are sure.

## 3. Where code goes (cheat sheet)

| What you want | Script type | Location |
|---------------|-------------|----------|
| Game rule, score, saving | `Script` | `ServerScriptService` |
| Behavior of one object | `Script` | Inside that object |
| Player input, camera, UI animation | `LocalScript` | `StarterPlayerScripts` or inside a UI in `StarterGui` |
| Shared helper functions | `ModuleScript` | `ReplicatedStorage` (shared) or `ServerStorage` (server only) |

📘 **Official:** Class references for these objects live in the engine reference: <https://create.roblox.com/docs/reference/engine>.

## 4. Client and server in one paragraph

📘 Roblox games run on a **server** and on each **player's device (client)**. The server is the trusted authority. Clients can be modified by cheaters, so the server must verify anything important. Communication between them uses **RemoteEvents** (one-way messages) and **RemoteFunctions** (request and reply). See the references for [RemoteEvent](https://create.roblox.com/docs/reference/engine/classes/RemoteEvent) and [RemoteFunction](https://create.roblox.com/docs/reference/engine/classes/RemoteFunction).

💡 **Rule of thumb:** *Never trust the client.* The client may *ask* ("I want to buy a sword"); the server *decides* ("do you have enough coins?").

## 5. Example: a button that gives a reward (client asks, server decides)

**Setup in Explorer:**

1. Insert a `RemoteEvent` into `ReplicatedStorage` and name it `ClaimReward`.
2. Create a `Script` in `ServerScriptService` named `RewardServer`.
3. Create a `LocalScript` inside a `TextButton` in a `ScreenGui` (inside `StarterGui`).

```lua
-- ServerScriptService/RewardServer (Script)
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local claimReward = ReplicatedStorage:WaitForChild("ClaimReward")

local COOLDOWN_SECONDS = 30
local lastClaim = {} -- [player] = os.clock() time of last claim

claimReward.OnServerEvent:Connect(function(player)
	local now = os.clock()
	local last = lastClaim[player]

	-- The SERVER enforces the cooldown, not the client.
	if last and now - last < COOLDOWN_SECONDS then
		return
	end
	lastClaim[player] = now

	local stats = player:FindFirstChild("leaderstats")
	local coins = stats and stats:FindFirstChild("Coins")
	if coins then
		coins.Value += 10
	end
end)

game:GetService("Players").PlayerRemoving:Connect(function(player)
	lastClaim[player] = nil -- clean up memory
end)
```

```lua
-- LocalScript inside the TextButton
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local claimReward = ReplicatedStorage:WaitForChild("ClaimReward")
local button = script.Parent

button.MouseButton1Click:Connect(function()
	claimReward:FireServer()
end)
```

This example needs the `leaderstats` folder with a `Coins` value from [Guide 03](03-using-claude-for-roblox-development.md).

## 6. Reading the Output window

| Output line looks like | Usually means |
|------------------------|---------------|
| `... is not a valid member of ...` | A name is misspelled or the object is not there (yet) |
| `attempt to index nil with ...` | A variable is `nil` (empty); something was not found |
| `Infinite yield possible on ...` | `WaitForChild` is waiting for something that never appears |
| Red text with a line number | Script error; the line number shows where to look |

Paste the full message and your script into your AI chat for help.

## 7. Studio habits that help

- 💡 Name every object clearly (`CoinCollector`, not `Script2`).
- 💡 Put scripts in the right services; avoid scattering them.
- 💡 Group related items in Folders.
- 💡 Test with **Play** for quick checks, and test with multiple players when your game is multiplayer (see Guide 11).
- 📘 Use Studio's collaboration features if you work with others: <https://create.roblox.com/docs/projects/collaboration>.

## 8. Common mistakes and solutions

| Mistake | Fix |
|---------|-----|
| Server code placed in a `LocalScript` (or reverse) | Check the table in section 3 |
| Pasting a script inside another script's text | Create a new script object each time |
| Giving the client the power to change score | Use a RemoteEvent; validate on the server |
| Running two copies of the same script | Search Explorer for duplicates (Ctrl/Cmd+Shift+F, or the Explorer search box) |
| Forgetting `Anchored` on parts | Set it in Properties |
| Editing during a running test | Press **Stop** first; changes in Play mode are discarded when you stop |

## 9. Practice

1. Build the reward button above and test the cooldown by clicking quickly.
2. Ask the AI: "What could a cheater do with this script? How would the server handle it?"
3. Add a second reward type and review the code with the prompt in [prompts/07-reviewing-code.md](../prompts/07-reviewing-code.md).

## 10. Official links

- Studio: <https://create.roblox.com/docs/studio>
- Scripting: <https://create.roblox.com/docs/scripting>
- RemoteEvent: <https://create.roblox.com/docs/reference/engine/classes/RemoteEvent>
- Collaboration: <https://create.roblox.com/docs/projects/collaboration>

**Previous:** [03](03-using-claude-for-roblox-development.md) · **Next:** [05 - Blender for 3D Assets](05-blender-for-3d-assets.md)
