# 07 - GitHub for Collaboration

**Goal:** Learn what GitHub is and use its website to store, share, and collaborate on your game's documentation and script text.
**Time:** About 40 minutes. **Level:** Beginner (no Git knowledge needed).

> Labels: 📘 **Official**, 💡 **Recommendation**, ⚠️ **Check first**. See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. What is GitHub?

**Git** is a system that records the history of changes to text files. **GitHub** is a website that stores Git projects (called **repositories**, or "repos") online so you can back them up, share them, and work with others.

- GitHub: <https://github.com/>
- Official docs: <https://docs.github.com/en>

## 2. What GitHub is good for (and not)

| Good for | Not good for |
|----------|--------------|
| Markdown notes and documentation | Large `.rbxl` game files and big binary assets |
| Luau script text files | Real-time co-editing inside Studio |
| History of changes | Secret data (passwords, keys, tokens) |
| Feedback via Issues and Pull Requests | Storing your only copy of anything |

💡 **Recommendation:** For editing the Roblox place itself with teammates, use Studio's collaboration tools: <https://create.roblox.com/docs/projects/collaboration>. Use GitHub for documentation, planning, and exported script text.

## 3. Create a GitHub account

1. Go to <https://github.com/> and choose **Sign up**.
2. Verify your email.
3. 💡 Turn on two-factor authentication in your account settings.

## 4. Create a repository on the website

1. Click the **+** at the top right → **New repository**.
2. Enter a name (for example `my-obby-game-notes`).
3. Choose **Public** (anyone can see) or **Private** (only people you invite). 💡 Choose Private for work in progress.
4. Optional: tick **Add a README file**.
5. Click **Create repository**.

## 5. Upload files with the website (no Git needed)

📘 **Official** steps are in GitHub's docs: <https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository>. In summary:

1. Open your repository's main page.
2. Click **Add file → Upload files** (or drag files into the page).
3. Add your files or folders.
4. Write a short commit message (for example "Add design notes").
5. Click **Commit changes**.

📘 GitHub's documentation currently states that browser uploads allow up to 100 files at once and up to 25 MiB per file. ⚠️ Check the page above for the current limits.

## 6. Edit a file on the website

1. Open the file.
2. Click the **pencil** icon.
3. Edit, then **Commit changes**.

## 7. Key words

| Word | Simple meaning |
|------|----------------|
| **Repository** | A project folder stored on GitHub |
| **Commit** | A saved snapshot of changes, with a message |
| **Branch** | A separate line of work |
| **Pull request (PR)** | A proposal to merge changes, which others can review |
| **Issue** | A task, question, or bug report |
| **Fork** | Your own copy of someone else's repository |

## 8. What not to upload

- 💡 Passwords, API keys, tokens, cookies, personal data.
- 💡 Roblox account information.
- 💡 Other people's copyrighted files.
- 💡 Huge binary files.

This repository's `.gitignore` already lists common files to skip, but `.gitignore` only helps when you use Git on your computer. **On the website, you choose what you upload**, so check your selection first.

## 9. Collaboration basics

1. **Use Issues** to list tasks: "Design stage 3", "Fix respawn bug".
2. **Use Pull Requests** for changes you want reviewed.
3. **Review** each other's work kindly and specifically.
4. **Use AI to help review**, but have a human read it too. See [Guide 10](10-debugging-and-code-review.md).

## 10. Example: asking AI to help write an Issue

```text
Help me write a clear GitHub Issue for this bug in my Roblox game.
Include: title, steps to reproduce, expected result, actual result, and the
error text. Here are my notes: [paste notes]
```

## 11. Common mistakes and solutions

| Mistake | Fix |
|---------|-----|
| Uploaded a secret by accident | Revoke or change it immediately (deleting the file does not remove it from history) |
| Upload "did nothing" | You must click **Commit changes** at the end |
| Files appear without their folders | Drag the folder itself, or use a browser that keeps folder structure; check after uploading |
| Hidden file (like `.gitignore`) missing | Show hidden files on your computer (Mac: Cmd+Shift+. in Finder) |
| Repository is empty | The commit may have failed or you uploaded to a different repository; check the URL |

## 12. Practice

1. Create a **Private** repository for your game notes.
2. Upload your Context Pack and one design note.
3. Edit one file on the website and commit the change.

## 13. Official links

- GitHub docs: <https://docs.github.com/en>
- Adding files: <https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository>

**Previous:** [06](06-obsidian-for-game-documentation.md) · **Next:** [08 - Building an AI Development Workflow](08-building-an-ai-development-workflow.md)
