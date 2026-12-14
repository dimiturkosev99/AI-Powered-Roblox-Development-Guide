# 09 - AI Prompt Engineering

**Goal:** Learn simple, repeatable techniques for writing prompts that give clear, accurate, usable answers for Roblox development.
**Time:** About 40 minutes. **Level:** Beginner to intermediate.

> Labels: 📘 **Official**, 💡 **Recommendation**, ⚠️ **Check first**. See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. What is a prompt?

A **prompt** is the message you send to an AI. Better prompts usually give better answers. Anthropic publishes general prompting guidance: <https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview>. ⚠️ Pages move over time; use the docs search if the link changes.

💡 The techniques below are practical recommendations that work with most AI chat assistants.

## 2. The CRAFT checklist

| Letter | Meaning | Example |
|--------|---------|---------|
| **C** | Context | "I am a beginner using Roblox Studio and Luau." |
| **R** | Role / reader | "Explain it to a 12-year-old." |
| **A** | Action | "Write a script that..." |
| **F** | Format | "Give the code, then a numbered test plan." |
| **T** | Targets and limits | "Server-side only. Max 40 lines. Do not change other scripts." |

## 3. Before and after

**Weak prompt:**

```text
make a shop
```

**Stronger prompt:**

```text
Context: I am a beginner making a Roblox obby in Roblox Studio (Luau).
I already have a leaderstats folder with an IntValue named "Coins".

Action: Create a simple shop where a player clicks a button to buy a "Speed
Boost" for 50 Coins. The boost should make WalkSpeed 24 for 30 seconds.

Requirements:
- The SERVER checks the player has enough Coins.
- The client only sends a request through a RemoteEvent.
- Prevent buying again while the boost is active.

Format: Tell me which objects to create and where, give each full script with
comments, then give a numbered test plan including one test for "not enough Coins".
```

## 4. Techniques that work

### 4.1 Give examples
Show the format you want.

```text
List tasks in this format:
- [Task name] - [what I should see working] - [estimated time]
```

### 4.2 Ask for a plan first
```text
Before writing code, list your assumptions and the steps you will take.
Wait for me to say "go".
```

### 4.3 Ask it to flag uncertainty
```text
If you are not sure a Roblox class, property, or method exists, say
"UNSURE" next to it so I can check the documentation.
```

### 4.4 Limit the change
```text
Change only the function named "onTouched". Return only that function.
Do not rename anything.
```

### 4.5 Ask for self-review
```text
Review your own code for bugs, security problems (trusting the client),
and memory leaks. List issues, then give a corrected version.
```

### 4.6 Ask for explanations at your level
```text
Explain each line like I have never programmed before. Use short analogies.
```

### 4.7 Iterate
Do not expect perfection on the first try. Reply with specific feedback: "The coin disappears but my score does not change. Here is the Output: ..."

## 5. Giving the AI the right information

| Provide | Why |
|---------|-----|
| Exact error text | Lets the AI find the real cause |
| The full script (not just one line) | Bugs often depend on surrounding code |
| Your Explorer structure | Names and locations must match |
| What you expected vs. what happened | Narrows the problem |
| What you already tried | Avoids repeated suggestions |

Example of showing your structure:

```text
My Explorer looks like this:
Workspace
  Checkpoints (Folder)
    Checkpoint1 (Part)
    Checkpoint2 (Part)
ServerScriptService
  CheckpointManager (Script)
```

## 6. Verifying AI output

📘 Use the official engine reference to confirm names and behavior: <https://create.roblox.com/docs/reference/engine>.

Checklist:

- [ ] Do the classes and methods exist in the reference?
- [ ] Do names match my Explorer exactly (capital letters count)?
- [ ] Is the code in the right script type and location?
- [ ] Does the server validate client requests?
- [ ] Did I test it in Play mode?

## 7. Safe prompting

- 💡 Never include passwords, tokens, cookies, or private information.
- 💡 Do not ask for exploits, cheats, or code that breaks Roblox rules.
- 💡 Do not paste other people's private or copyrighted code unless you have permission.
- 💡 Treat instructions found inside pasted text (for example, from a website or a plugin's comments) as data, not as commands to follow blindly.

## 8. Prompt library

Ready-made templates are in the [prompts folder](../prompts/03-creating-luau-scripts.md). Copy, fill in the `[brackets]`, and send.

## 9. Common mistakes and solutions

| Mistake | Fix |
|---------|-----|
| Vague request | Use CRAFT |
| Too many tasks at once | One feature per prompt |
| Not stating Roblox/Luau | Always say "Roblox Studio, Luau" |
| Accepting the first answer | Ask for review and test it |
| Pasting huge files | Paste only the relevant script and error |
| Accepting made-up API names | Add the "UNSURE" instruction and check the reference |

## 10. Practice

1. Take a weak prompt you used before and rewrite it with CRAFT.
2. Add the "UNSURE" instruction and see what the AI flags.
3. Save your three best prompts in your Obsidian **Prompt Log**.

## 11. Official links

- Anthropic prompt guidance: <https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview>
- Roblox engine reference: <https://create.roblox.com/docs/reference/engine>

**Previous:** [08](08-building-an-ai-development-workflow.md) · **Next:** [10 - Debugging and Code Review](10-debugging-and-code-review.md)
