# Prompt: Testing Game Systems

Use this to create test plans and find edge cases for any system in your game.

**Related guides:** [11 Testing and Optimization](../docs/11-testing-and-optimization.md) · [10 Debugging](../docs/10-debugging-and-code-review.md)

---

## Template

```text
I am testing a system in my Roblox game (Roblox Studio, Luau). I am a beginner.

System: [e.g. coin collection and leaderboard]
How it should work (rules):
[paste your rules or a short description]
Relevant scripts and objects:
[names and locations]

Please create a test plan:
1. A table with columns: #, Test name, Steps, Expected result, Pass/Fail.
2. Include: normal-use tests, failure tests (wrong or repeated actions),
   multiplayer tests (2+ players), leave-and-rejoin tests, and rapid-click or
   spam tests.
3. At least 10 tests, ordered from most important to least important.
4. A list of "what could go wrong?" ideas I may not have thought of.
5. For each test, say whether I can do it alone in Studio or if I need
   a multi-player test or another device.
6. Tell me which Studio test options to look up in the official documentation
   rather than guessing menu names.
```

## Performance-check prompt

```text
My game feels slow when [describe situation]. Give me a step-by-step plan to
MEASURE the problem first (not guess), using Roblox Studio's official tools.
Tell me what to look up in the documentation. Then list likely causes ranked
by how common they are for beginner games.
```

Official starting point: <https://create.roblox.com/docs/performance-optimization>

## Test log template

```markdown
| # | Test | Date | Result | Notes / Bug link |
|---|------|------|--------|------------------|
| 1 | Coin pickup | 2026-01-01 | Pass | |
| 2 | Double pickup | 2026-01-01 | Fail | Score increased by 2; fixed with "collected" flag |
```

## Tips

- 💡 Re-run important tests after every change (regression testing).
- 💡 AI suggests tests; **you** run them and record results.
- 💡 Ask friends to try to "break" your game; note what they do.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Only testing the happy path | Add failure and spam tests |
| No record of results | Keep a test log |
| Testing only alone | Test with two or more players |
