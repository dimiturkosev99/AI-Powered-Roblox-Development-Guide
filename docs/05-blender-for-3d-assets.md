# 05 - Blender for 3D Assets

**Goal:** Plan, model, and import a simple 3D asset into Roblox Studio, using AI to help with planning and troubleshooting.
**Time:** About 60 minutes. **Level:** Beginner.

> Labels: 📘 **Official**, 💡 **Recommendation**, ⚠️ **Check first**. See the [README](../README.md#how-to-read-this-guide-facts-vs-recommendations).

---

## 1. What is Blender?

Blender is a free, open-source 3D creation program. You use it to make custom models (meshes) that you can bring into Roblox Studio.

- Download and official site: <https://www.blender.org/>
- Official manual: <https://docs.blender.org/manual/en/latest/>
- 📘 Roblox's own documentation covers working with Blender: <https://create.roblox.com/docs/art/blender>

⚠️ **Check first:** Blender versions, menus, and shortcuts change between releases. If your screen differs from a tutorial, check the manual for your version.

## 2. Do you need Blender?

💡 **Recommendation:** Many first games need no custom models. Roblox Studio's built-in parts (blocks, spheres, wedges, cylinders) are enough for an obstacle course. Use Blender when you want a distinctive prop, such as a custom key, tree, or sword.

## 3. What AI can and cannot do here

| AI can | AI cannot |
|--------|-----------|
| Suggest a model's shapes and proportions | See or edit your Blender scene |
| Explain Blender tools and terms | Guarantee exact button locations in your version |
| Give a step-by-step plan for a simple object | Replace practice |
| Help troubleshoot import problems if you describe them | Check licensing of assets you did not make |

💡 Ask it to name the tool or menu, then confirm in the Blender manual.

## 4. Plan before you model

Use the prompt in [prompts/06-creating-3d-assets.md](../prompts/06-creating-3d-assets.md). For a simple "golden key":

```text
I am a Blender beginner making a low-detail golden key for a Roblox game.
Describe it as 3-5 simple shapes I can build from basic primitives (cube,
cylinder, torus). Give approximate proportions relative to each other and a
short step-by-step plan using the Blender manual's tool names. Keep the model
low-polygon.
```

## 5. Model a simple key (outline)

1. Open Blender and delete the default cube if you do not need it (select, press **X**, confirm).
2. Add a **Torus** (the key's ring): **Add → Mesh → Torus**.
3. Add a **Cylinder** (the shaft), scale it long and thin, and place it next to the ring.
4. Add one or two small **Cubes** (the teeth) along the shaft.
5. Select all parts and **join** them into one object (**Ctrl/Cmd+J**) or keep them as separate parts, depending on your plan.
6. Apply scale: **Object → Apply → All Transforms**. 💡 This avoids size surprises on import.
7. Give the object a simple name, such as `GoldenKey`.

## 6. Keep it simple (recommendations)

- 💡 Use few polygons. Complex meshes can hurt performance. ⚠️ Roblox has limits and guidelines for mesh complexity; check the current numbers in the official docs: <https://create.roblox.com/docs/art/blender> and the [performance documentation](https://create.roblox.com/docs/performance-optimization).
- 💡 Use real-world-like proportions; resize in Studio afterwards.
- 💡 Keep the origin point at a sensible place (such as the base of the object).
- 💡 Use simple materials or vertex colors, then adjust color in Studio.

## 7. Export from Blender

1. Select your object.
2. **File → Export**, and choose a format that Roblox Studio accepts. ⚠️ **Check first:** Supported formats and recommended export settings are listed in the Roblox docs linked above (commonly FBX or OBJ are mentioned; confirm for your Studio version).
3. In the export dialog, choose to export **selected objects only**.
4. Save the file in a folder for your project's art files.

## 8. Import into Roblox Studio

1. In Studio, open the import tool. ⚠️ Menu names differ by version; the official Blender page shows the current steps: <https://create.roblox.com/docs/art/blender>.
2. Choose your exported file and review the import preview.
3. Import, then find the new object in **Explorer** (Workspace).
4. Check **Size**, **Anchored**, and **CanCollide** in **Properties**.
5. Move it into a **Folder** and test in Play mode.

## 9. Example: a collectible key script

After importing, if the key is a `MeshPart` named `GoldenKey` in Workspace:

```lua
-- Script inside the GoldenKey MeshPart
local Players = game:GetService("Players")
local key = script.Parent
local picked = false

key.Touched:Connect(function(hit)
	if picked then return end
	local player = Players:GetPlayerFromCharacter(hit.Parent)
	if not player then return end

	picked = true
	print(player.Name .. " picked up the golden key!")
	key:Destroy()
end)
```

## 10. Copyright and licensing

- 💡 Only upload models you made or have clear permission to use.
- 💡 Do not import models copied from other games, movies, or brands.
- 📘 Read Roblox's rules and the Terms of Use before uploading. Start at <https://en.help.roblox.com/hc/en-us>.

## 11. Common mistakes and solutions

| Mistake | Fix |
|---------|-----|
| Model imports huge or tiny | Apply transforms in Blender; adjust **Size** in Studio |
| Model looks dark or black | Check normals (face orientation) in Blender; see the manual's section on normals |
| Model has too many triangles | Simplify shapes; remove hidden faces; avoid unneeded subdivision |
| Lost the original file | Keep the `.blend` file in a backup folder (not in this Git repo; `.gitignore` excludes game and backup files) |
| Origin in the wrong place | Set the origin in Blender before export |
| Import fails | Re-export with default options; check the official Roblox page for supported formats |

## 12. Practice

1. Make a three-part model (a simple mushroom: cylinder + sphere + smaller spheres).
2. Export, import, and place three copies in your world.
3. Ask your AI to review your plan for polygon count and suggest simplifications.

## 13. Official links

- Blender: <https://www.blender.org/>
- Blender manual: <https://docs.blender.org/manual/en/latest/>
- Roblox and Blender: <https://create.roblox.com/docs/art/blender>
- Roblox performance: <https://create.roblox.com/docs/performance-optimization>

**Previous:** [04](04-using-roblox-studio-with-ai.md) · **Next:** [06 - Obsidian for Game Documentation](06-obsidian-for-game-documentation.md)
