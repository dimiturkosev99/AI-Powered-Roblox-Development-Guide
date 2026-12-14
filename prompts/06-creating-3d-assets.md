# Prompt: Creating 3D Assets

Use this to plan a simple 3D model for Blender and Roblox Studio.

**Related guides:** [05 Blender for 3D Assets](../docs/05-blender-for-3d-assets.md)

---

## Template

```text
I am a Blender beginner making a low-detail 3D model for a Roblox game.

Asset: [e.g. golden key / wooden crate / mushroom]
Style: [e.g. cartoony, low-polygon, bright colors]
Where it is used: [e.g. collectible in an obstacle course]
Approximate real-world size: [e.g. as big as a player's hand]

Please provide:
1. A breakdown of the model into 3-6 simple shapes (cube, cylinder, sphere,
   torus, etc.), with approximate proportions relative to each other.
2. Step-by-step Blender instructions using the tool and menu names from the
   official Blender manual. Mention that menus may differ by version.
3. Tips to keep the polygon count low.
4. A short color/material plan (simple colors that I can change in Roblox Studio).
5. A checklist before export: apply transforms, origin placement, naming.
6. A reminder to check Roblox's current import steps and mesh limits in the
   official documentation (do not state specific limits as fact).
7. Three common mistakes beginners make with this kind of model.
```

## After modeling

- Follow import steps in [Guide 05](../docs/05-blender-for-3d-assets.md).
- Official Roblox + Blender page: <https://create.roblox.com/docs/art/blender>.

## Troubleshooting prompt (import problems)

```text
I exported a model from Blender and imported it into Roblox Studio. Problem:
[describe, e.g. "it is 100 times too big" or "it looks black"].
My Blender version: [version]. Export format: [format]. Export settings: [list].
What are the most likely causes, and what should I check first? Tell me which
suggestions I should confirm in the official Roblox or Blender documentation.
```

## Rules

- 💡 Only use assets you made or have permission to use.
- 💡 Do not ask AI to recreate copyrighted characters, logos, or brand items.

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Too much detail | Use fewer shapes and polygons |
| No scale check | Apply transforms before export |
| Copying someone else's design | Make an original design |
