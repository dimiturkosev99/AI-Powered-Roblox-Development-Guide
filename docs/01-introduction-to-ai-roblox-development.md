# 01 - Introduction to AI Roblox Development

**Goal:** Understand what AI can and cannot do for your Roblox project, and the mindset that makes it useful.
**Time:** About 15 minutes. **Level:** Absolute beginner.

> Labels used in this guide: 📘 **Official** (backed by a linked source), 💡 **Recommendation** (author's advice), ⚠️ **Check first** (changes often). See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. What is Roblox development?

Roblox is a platform where people create and play 3D experiences (often called "games"). You build them with **Roblox Studio**, a free creation tool, and you write code in **Luau**, Roblox's programming language.

📘 **Official:** Roblox's documentation home is the Creator Hub: <https://create.roblox.com/docs>. Luau has its own documentation page: <https://create.roblox.com/docs/luau>.

A Roblox experience is made of:

| Part | What it is | Example |
|------|-----------|---------|
| **Parts and models** | 3D objects in the world | A platform, a tree, a door |
| **Scripts** | Code that makes things happen | A coin that adds to your score |
| **UI** | Menus and on-screen displays | A score counter |
| **Services** | Built-in systems you call from code | `Players`, `DataStoreService` |

## 2. What is "AI-powered" development?

It means using an **AI assistant** (a chatbot such as Claude) as a helper while you build. It can:

- Explain concepts in plain language.
- Suggest a game plan and break it into small tasks.
- Draft Luau scripts for you to test.
- Explain error messages.
- Review code and point out risks.

💡 **Recommendation:** Treat the AI like a fast, friendly tutor who sometimes makes mistakes. You still need to read, run, and understand what it gives you.

## 3. What AI cannot do for you

| Limitation | What it means for you |
|-----------|----------------------|
| It cannot see your Studio project unless you show it | Paste code, error text, and a description of your setup. |
| It can be confidently wrong | Always test. Check names of services and properties in the official reference. |
| It may use outdated information | Tool menus and APIs change. ⚠️ Check the docs when something does not match. |
| It does not know your goals unless you say them | Give clear, specific instructions (see [Guide 09](09-ai-prompt-engineering.md)). |
| It is not responsible for your game | You are responsible for what you publish. |

## 4. The core workflow

```text
Idea → Plan → Small task → Ask AI → Test in Studio → Fix → Save → Repeat
```

1. **Idea:** One sentence describing your game.
2. **Plan:** A list of features, smallest first.
3. **Small task:** One feature at a time (for example, "a coin that gives 1 point").
4. **Ask AI:** Use a clear prompt.
5. **Test in Studio:** Press Play and watch the Output window.
6. **Fix:** Paste errors back to the AI.
7. **Save:** Save your place and your notes.

## 5. A first example

Here is a prompt a beginner could send:

```text
I am a complete beginner using Roblox Studio. I want a Part named "Coin" that
adds 1 to a player's score when they touch it, then disappears.
Please:
1. Explain which kind of script to use and where to put it.
2. Give me the complete Luau script with comments.
3. Tell me how to test it, step by step.
```

A good answer explains where the script goes, gives the code, and gives test steps. You then try it. If it fails, you copy the error from the **Output** window back to the AI.

## 6. Safety and honesty basics

- 💡 Never paste passwords, cookies, or private information into an AI chat.
- 💡 Do not publish AI-generated content you do not understand or have not tested.
- 📘 Follow Roblox rules when you publish. Start from the Roblox help center: <https://en.help.roblox.com/hc/en-us>.
- 💡 Use assets (models, images, sounds) only if you have the right to use them.

## 7. Common mistakes and solutions

| Mistake | Why it happens | Fix |
|---------|---------------|-----|
| Asking for a whole game in one prompt | Too much at once; the code becomes messy | Ask for one small feature at a time |
| Copying code without reading it | It feels faster | Ask the AI to explain each line, then test |
| Not saying what went wrong | The AI has to guess | Paste the exact error text and the script |
| Believing every answer | AI sounds sure even when wrong | Verify names in the [engine reference](https://create.roblox.com/docs/reference/engine) |
| Skipping saves | Studio crash or mistake | Save often; see [Guide 07](07-github-for-collaboration.md) for backups of notes |

## 8. Practice

1. Write one sentence describing a simple game you would like to make.
2. List three features, smallest first.
3. Ask an AI assistant to turn them into a numbered task list.

## 9. Official links

- Creator Hub documentation: <https://create.roblox.com/docs>
- Luau: <https://create.roblox.com/docs/luau>
- Engine API reference: <https://create.roblox.com/docs/reference/engine>

**Next:** [02 - Setting Up Roblox Studio](02-setting-up-roblox-studio.md)
