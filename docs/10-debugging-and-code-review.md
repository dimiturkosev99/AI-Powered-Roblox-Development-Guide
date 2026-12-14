# 10 - Debugging and Code Review

**Goal:** Find and fix bugs methodically, and review AI-written code for correctness and safety before you trust it.
**Time:** About 45 minutes. **Level:** Beginner to intermediate.

> Labels: 📘 **Official**, 💡 **Recommendation**, ⚠️ **Check first**. See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. What is debugging?

A **bug** is a mistake that makes a program behave wrongly. **Debugging** is finding and fixing it. Every developer does this daily; it is a normal skill, not a failure.

## 2. The 6-step debugging method

1. **Reproduce:** Make the bug happen reliably. Write the steps.
2. **Read the error:** Open **View → Output**. Note the message and line number.
3. **Isolate:** Disable other scripts or test in a fresh place to find the cause.
4. **Inspect:** Use `print` statements or Studio's debugging tools. 📘 Studio's debugger documentation is part of the Studio docs: <https://create.roblox.com/docs/studio>. ⚠️ Check current features there.
5. **Fix:** Change one thing.
6. **Verify:** Re-run your reproduction steps.

## 3. Reading common Luau errors

| Message pattern | Meaning | Typical fix |
|-----------------|---------|-------------|
| `X is not a valid member of Y` | Name wrong or object missing | Check spelling, capitals, location; use `WaitForChild` if it loads later |
| `attempt to index nil with 'Z'` | A variable is `nil` | Print the variable; check what it should be |
| `attempt to call a nil value` | Function does not exist | Check the name and that the module returned it |
| `Infinite yield possible on ...` | `WaitForChild` never finds the item | Fix the name or create the object |
| `attempt to compare number with nil` | A value is missing | Initialize it before comparing |
| Script does nothing, no error | Wrong location, disabled, or event never fires | Print at the start; check script type and location |

## 4. Debug with `print`

```lua
local Players = game:GetService("Players")

local function onPlayerAdded(player)
	print("Player joined:", player.Name)
	local stats = player:FindFirstChild("leaderstats")
	print("Has leaderstats?", stats ~= nil)
end

Players.PlayerAdded:Connect(onPlayerAdded)
```

💡 Remove or reduce noisy `print` lines when finished.

## 5. Using AI to debug

Use [prompts/04-debugging-scripts.md](../prompts/04-debugging-scripts.md). Give the AI:

1. The **exact** error.
2. The **full script**.
3. Where it is located and its type.
4. What you expected and what happened.
5. What you tried.

Then ask for **the cause explained first, then the fix**. 💡 Understanding the cause prevents repeat bugs.

## 6. Code review checklist

Whether you wrote the code or an AI did, check:

### Correctness
- [ ] Does it do what the task asks?
- [ ] Are all variable and object names correct?
- [ ] Are edge cases handled (player leaves, object missing)?

### Security (server vs. client)
- [ ] Does the server validate everything a client sends through RemoteEvents?
- [ ] Are rewards, currency, and stats changed only on the server?
- [ ] Are cooldowns and limits enforced on the server?

📘 See the [RemoteEvent reference](https://create.roblox.com/docs/reference/engine/classes/RemoteEvent).

### Performance
- [ ] Are there loops that run constantly without need (`while true do` with no wait)?
- [ ] Are connections cleaned up when objects or players are removed?
- [ ] Is expensive work done every frame when once would do?

### Readability
- [ ] Clear names, helpful comments, small functions.

## 7. Example review: spot the problems

```lua
-- BAD EXAMPLE: do not use
local event = game.ReplicatedStorage.GiveCoins

event.OnServerEvent:Connect(function(player, amount)
	player.leaderstats.Coins.Value += amount
end)
```

**Problems:**

1. The client chooses `amount`. A cheater can send `1000000`.
2. No check that `amount` is a number or reasonable.
3. `player.leaderstats` may not exist yet (error).

**Improved version:**

```lua
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local event = ReplicatedStorage:WaitForChild("ClaimDailyReward")

local REWARD_AMOUNT = 25 -- decided by the server

event.OnServerEvent:Connect(function(player)
	local stats = player:FindFirstChild("leaderstats")
	local coins = stats and stats:FindFirstChild("Coins")
	if not coins then return end

	-- Add your own check here: for example, only once per day.
	coins.Value += REWARD_AMOUNT
end)
```

The client now only *asks*; the server chooses the amount. You still need a once-per-day rule (see [Guide 04](04-using-roblox-studio-with-ai.md) for a cooldown example).

## 8. Using AI to review

Use [prompts/07-reviewing-code.md](../prompts/07-reviewing-code.md). 💡 Ask for issues ranked by severity, and ask it to mark anything it is unsure about. Then verify the important ones yourself in the docs and in Studio.

💡 A second AI "opinion" can catch different things, but neither replaces testing.

## 9. Avoid these AI-debugging traps

| Trap | What to do |
|------|-----------|
| AI says "this will definitely fix it" | Test anyway |
| Fix creates a new bug | Revert; tell the AI exactly what changed |
| AI rewrites whole script | Ask for the smallest change |
| Fixing symptoms, not cause | Ask "Why did this happen?" |
| Going in circles | Start fresh: summarize the problem in 5 lines and begin a new chat |

## 10. Common mistakes and solutions

| Mistake | Fix |
|---------|-----|
| Changing many things at once | One change at a time |
| Ignoring warnings | Read them; many point to real issues |
| Not saving a working version | Keep a "last working" copy |
| Debugging only in Play Solo | Test with multiple players when relevant (see Guide 11) |
| Not logging the bug | Add it to your Obsidian bug list with the fix |

## 11. Practice

1. Take the BAD EXAMPLE and ask an AI to review it. Compare its answer with section 7.
2. Create a deliberate typo error and use the Output message to find it.
3. Record the bug and fix in your bug list.

## 12. Official links

- Studio docs: <https://create.roblox.com/docs/studio>
- Scripting docs: <https://create.roblox.com/docs/scripting>
- Luau language site: <https://luau.org/>
- Engine reference: <https://create.roblox.com/docs/reference/engine>

**Previous:** [09](09-ai-prompt-engineering.md) · **Next:** [11 - Testing and Optimization](11-testing-and-optimization.md)
