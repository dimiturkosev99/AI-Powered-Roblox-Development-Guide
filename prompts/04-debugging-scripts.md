# Prompt: Debugging Scripts

Use this when something does not work. The more exact your information, the better the help.

**Related guides:** [10 Debugging and Code Review](../docs/10-debugging-and-code-review.md)

---

## Template

```text
I have a bug in my Roblox game (Roblox Studio, Luau). I am a beginner.

What I expected: [describe]
What actually happens: [describe]
Exact error from the Output window (copy and paste, include line numbers):
[paste error, or "no error"]

The script:
- Type: [Script / LocalScript / ModuleScript]
- Location: [e.g. ServerScriptService]
Code:
[paste the full script]

My Explorer structure (relevant part):
[paste]

What I already tried:
[list]

Please:
1. Explain the likely CAUSE in simple words first.
2. Give the smallest fix (show only the changed lines, with context).
3. Explain how to test that it is fixed.
4. If you cannot tell the cause from what I gave you, ask me up to 3 questions
   or suggest print statements to add, instead of guessing.
5. Mark anything you are unsure about as "UNSURE".
```

## Short version (for quick bugs)

```text
Roblox Luau error: "[exact error]"
Script (in [location]):
[code]
Explain the cause and the smallest fix.
```

## After the fix

1. Test the original steps again.
2. Record the bug and fix in your notes ([Guide 06](../docs/06-obsidian-for-game-documentation.md)).
3. Ask: "How can I avoid this kind of bug next time?"

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Only pasting the error line | Paste the full script and the error |
| Retyping the error from memory | Copy and paste exactly |
| AI rewrites everything | Add: "Change as little as possible." |
| Stuck in a loop of fixes | Start a new chat with a 5-line summary of the problem |
