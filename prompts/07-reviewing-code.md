# Prompt: Reviewing Code

Use this to get a structured review of your script (or AI-written code) before you trust it.

**Related guides:** [10 Debugging and Code Review](../docs/10-debugging-and-code-review.md) · [04 Studio with AI](../docs/04-using-roblox-studio-with-ai.md)

---

## Template

```text
Act as a careful Roblox (Luau) code reviewer. I am a beginner, so explain simply.

Script type and location: [e.g. Script in ServerScriptService]
Purpose of the script: [one sentence]
Code:
[paste full script]

Review these areas and give each a short section:
1. Correctness: does it do what it should? Any bugs or missing cases?
2. Security: does the server trust anything from the client (RemoteEvents,
   RemoteFunctions)? Can a player cheat or send bad values?
3. Performance: needless loops, memory leaks, uncleaned connections,
   excessive RemoteEvent firing.
4. Readability: names, comments, structure.
5. Roblox best practices: correct services, correct script type and location.

Format:
- List issues ranked High / Medium / Low, each with: line or function,
  what is wrong, why it matters, and the smallest fix.
- Then show an improved version of only the parts that need to change.
- Mark anything you are unsure about as "UNSURE" so I can verify it in the
  official documentation.
- Finish with 3 tests I should run to confirm the fixes.
```

## Security-focused follow-up

```text
List every place where a value comes from the client. For each, say how the
server validates it (type, range, ownership, cooldown) or what is missing.
```

## Tips

- 💡 Do the review in a **new chat** from the one that wrote the code, to get a fresh view.
- 💡 Verify any claimed API behavior in the [engine reference](https://create.roblox.com/docs/reference/engine).
- 💡 A review is not a test. Run the code in Studio.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Pasting only part of the code | Paste the whole script |
| Taking every suggestion as correct | Verify high-impact suggestions |
| Over-engineering for a small game | Ask: "Which of these matter for a beginner game?" |
