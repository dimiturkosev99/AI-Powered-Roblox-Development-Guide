# 02 - Setting Up Roblox Studio

**Goal:** Install Roblox Studio, create your first place, and learn the windows you will use every day.
**Time:** About 30 minutes. **Level:** Beginner.

> Labels: 📘 **Official**, 💡 **Recommendation**, ⚠️ **Check first**. See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. What you need

- A computer that can run Roblox Studio. ⚠️ Check the current system requirements in the official docs: <https://create.roblox.com/docs/studio>.
- A Roblox account. 💡 Use an account you control, with a strong password and two-step verification if offered.
- A stable internet connection for download and sign-in.

## 2. Install Roblox Studio

1. Go to the Creator Hub: <https://create.roblox.com/>.
2. Sign in with your Roblox account.
3. Find the option to download Roblox Studio and run the installer. ⚠️ Button names and locations can change.
4. When installation finishes, open Roblox Studio and sign in.

If something fails, search the official help center: <https://en.help.roblox.com/hc/en-us>.

## 3. Create your first place

1. In Studio, choose to create a **new** experience. Pick the **Baseplate** template (a flat, empty world), or a similar simple template if Baseplate is not listed. ⚠️ Template names can change.
2. Wait for the world to load.
3. Save it: use the **File** menu. You can save to Roblox (cloud) or to a file on your computer. 💡 Save early and often.

## 4. The windows you will use

| Window | What it does | How to open it |
|--------|--------------|----------------|
| **Viewport** | The 3D world where you build | Open by default |
| **Explorer** | A tree of every object in your game | **View** tab → Explorer |
| **Properties** | Settings of the selected object (color, size, name) | **View** tab → Properties |
| **Toolbox** | Browse assets (models, images, audio) | **View** tab → Toolbox |
| **Output** | Shows messages and errors from scripts | **View** tab → Output |

💡 If a window disappears, look in the **View** tab to bring it back.

## 5. Important places in the Explorer

📘 **Official:** Roblox organizes game contents into *services*. See the class reference for each one: <https://create.roblox.com/docs/reference/engine>.

| Location | Typical use |
|----------|-------------|
| `Workspace` | Everything physically in the 3D world |
| `ServerScriptService` | Server scripts (run on Roblox's server) |
| `ReplicatedStorage` | Shared items and modules that both server and clients can read |
| `ServerStorage` | Items only the server can see |
| `StarterPlayer` → `StarterPlayerScripts` | Scripts that run for each player on their device |
| `StarterGui` | Screen UI copied to each player |

💡 **Recommendation:** When you ask an AI for a script, always ask **where** to place it. Wrong placement is one of the most common beginner problems.

## 6. Three kinds of scripts

| Type | Runs where | Use for |
|------|-----------|---------|
| `Script` | Server | Game rules, scoring, saving data |
| `LocalScript` | The player's device | Input, camera, UI effects |
| `ModuleScript` | Wherever it is required | Reusable code shared by other scripts |

## 7. Your first script (a hands-on test)

1. In Explorer, hover over `ServerScriptService`, click the **+** button, and choose **Script**.
2. Replace the code with:

```lua
-- My first script: prints a message when the game starts.
print("Hello from my first Roblox script!")
```

3. Press **Play** (the Play button on the Home or Test tab).
4. Look in the **Output** window. You should see the message.
5. Press **Stop**.

If you see the message, Studio and scripting work.

## 8. Build a simple object

1. In the **Home** tab, insert a **Part** (a block).
2. With the Part selected, open **Properties**.
3. Change **Name** to `Coin`, **Color** to yellow, and make **Anchored** checked so it does not fall.
4. Press **Play** to confirm it stays in place.

## 9. Common mistakes and solutions

| Mistake | Fix |
|---------|-----|
| Cannot find a window | Use the **View** tab to reopen it |
| Script does nothing | Check it is inside a place that runs it (for example `ServerScriptService`) and that it is not disabled |
| Part falls through the world | Check **Anchored** in Properties |
| No Output messages | Open **View → Output** and check you pressed Play |
| Lost work | Save often; use cloud save or file save from the **File** menu |

## 10. Practice

1. Make a new Baseplate place and save it.
2. Add three colored parts and rename them.
3. Add a script that prints each part's name. (Ask an AI: "Write a Luau script that prints the name of every child of Workspace." Then test it.)

## 11. Official links

- Studio documentation: <https://create.roblox.com/docs/studio>
- Scripting documentation: <https://create.roblox.com/docs/scripting>
- Engine reference: <https://create.roblox.com/docs/reference/engine>

**Previous:** [01](01-introduction-to-ai-roblox-development.md) · **Next:** [03 - Using Claude for Roblox Development](03-using-claude-for-roblox-development.md)
