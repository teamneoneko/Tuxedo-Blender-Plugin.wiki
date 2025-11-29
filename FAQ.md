# FAQ - Frequently Asked Questions

## General Questions

### What is Tuxedo Blender Plugin?

Tuxedo is a baking and optimization tool for Blender that creates performant game-ready models by generating texture atlases, reducing polygon counts, and exporting to multiple platforms simultaneously.

### Is this the official Tuxedo?

No, this is the **unofficial version** maintained by the Neoneko team. The original Tuxedo was abandoned and stopped working with modern Blender versions. We've updated and maintained it for Blender 5.0+.

### What's the difference between Tuxedo and Cats?

- **Cats** - Import and prepare models (MMD, XNALara, etc.), fix armatures, set up eye tracking
- **Tuxedo** - Bake and optimize models, create texture atlases, decimate, export to platforms

They complement each other! Use Cats to import/prep, then Tuxedo to bake/optimize.

### Which Blender versions are supported?

Only **Blender 5.0 and above**. We do not support older versions.

### Can I use Tuxedo with the original Cats?

No, you should use the [Unofficial Cats Blender Plugin](https://github.com/teamneoneko/Cats-Blender-Plugin-Unofficial-) also maintained by Neoneko, which is also updated for Blender 5.0+.

---

## Installation & Setup

### Where do I download Tuxedo?

Get the latest version from:
- **Official Website:** [tuxedo.neoneko.xyz](https://tuxedo.neoneko.xyz/) - Find the right version for your Blender easily
- **GitHub Releases:** [Latest Release](https://github.com/teamneoneko/Unofficial-Tuxedo-Blender-Plugin/releases)

### Do I extract the ZIP file?

**No!** Install the ZIP file directly through Blender's Extensions system. Do not extract it.

### I can't find the Tuxedo tab!

1. Press **N** to open the sidebar
2. Scroll down to find the **Tuxedo** tab
3. If missing, check Edit > Preferences > Extensions to ensure it's enabled
4. Try restarting Blender

### How do I enable GPU baking?

1. Edit > Preferences > System
2. Under Cycles Render Devices, select your GPU backend (CUDA, OptiX, HIP, Metal)
3. Check the box next to your GPU
4. In Tuxedo panel, set Bake Device to GPU

---

## Baking Questions

### How long does baking take?

- **With GPU:** 5-20 minutes for average models
- **With CPU:** 20-90 minutes for average models
- **Factors:** Resolution, polygon count, number of passes, AO/projected lighting

### Must I save my project first?

**Yes!** Tuxedo creates output files relative to your `.blend` file location. Save your project before baking.

### Where are the baked files saved?

In a `Tuxedo Bake` folder in the same directory as your `.blend` file. Inside are subfolders for each platform.

### My bake failed! What do I do?

Check the [Troubleshooting](Troubleshooting) page. Common issues:
- Materials without nodes enabled
- Unapplied scale/rotation
- Overlapping UVs
- Missing Cycles addon
- GPU not configured

### Can I bake for multiple platforms at once?

Yes! That's one of Tuxedo's strengths. Click multiple Auto-Detect buttons or manually add platforms. All will be baked simultaneously.

### The bake is too slow!

- Enable GPU baking (10x faster!)
- Lower resolution (try 2048 instead of 4096)
- Disable passes you don't need
- Disable Ambient Occlusion or Projected Lighting
- Enable Draft Quality for test bakes

---

## UV & Texture Questions

### My UV islands are overlapping themselves!

Set **Overlap Correction** to:
- **Unmirror** - if mirrored symmetrically
- **Reproject** - if severely overlapping or broken

### My textures look blurry!

- Increase **Resolution** (try 4096x4096)
- Enable **Sharpen**
- Enable **Prioritize Face** if face is blurry
- Check that your original textures are high quality

### My textures are noisy/grainy!

- Enable **Denoise**
- Disable **Draft Quality**
- Increase sample count in Cycles settings
- Use GPU baking for better quality

### Some areas get no texture detail!

- Apply scale to all objects (**Ctrl+A** > All Transforms)
- Check that **Generate UVMap** is enabled
- Ensure objects have materials assigned
- Try increasing **Resolution**

### Face is too small in the texture!

- Enable **Prioritize Face**
- Increase the scale factor (try 3.0x)
- Ensure face bones are properly detected

---

## Decimation & Optimization

### What triangle counts should I target?

**VRChat Quest:**
- Good: 10,000 tris
- Medium: 15,000 tris
- Maximum: 20,000 tris (some users may hide you)

**VRChat Desktop:**
- Good: 70,000 tris
- Excellent: 32,000 tris

**Garry's Mod:**
- Maximum per mesh: 10,000 tris (hard limit)

### My decimated model looks wrong!

- Enable **Animation Weighting** to preserve shapekey areas
- Enable **Preserve Seams** to maintain UV boundaries
- Use lower decimation targets
- Check that you have **Normal** bake pass enabled (preserves detail)

### Shapekeys broke after decimation!

- Use **Smart Decimation** in the Tools panel instead
- Enable **Animation Weighting** and **Include Shapekeys**
- Don't decimate too aggressively

---

## Platform-Specific Questions

### VRChat - Desktop

**Q:** What passes should I use?
**A:** Diffuse, Normal, Smoothness, Metallic, Emission. Enable AO for extra depth.

**Q:** What resolution?
**A:** 4096x4096 for Excellent, 2048x2048 for Good.

**Q:** What shader in Unity?
**A:** Standard shader works great.

### VRChat - Quest

**Q:** What passes should I use?
**A:** Diffuse (with AO pre-baked), Normal. Optionally Smoothness.

**Q:** What resolution?
**A:** 2048x2048 is the sweet spot.

**Q:** What shader in Unity?
**A:** 
- Diffuse only: `VRChat/Mobile/Diffuse` or `VRChat/Mobile/Toon Lit`
- Diffuse + Normal: `VRChat/Mobile/Bumped Diffuse`
- Full PBR: `VRChat/Mobile/Standard Lite`

**Q:** Should I enable GPU Instancing?
**A:** Yes! Very important for Quest performance.

### Garry's Mod

**Q:** My bones are wrong!
**A:** Check the Warnings tab. Tuxedo will automatically convert to ValveBiped bones, but you need proper source bones.

**Q:** T-Pose errors?
**A:** Your arm bones must be perfectly horizontal (T-pose). Check warnings for specific bones and rotation amounts.

**Q:** Where's my Steam library path?
**A:** Tuxedo tries to auto-detect it. If it fails, set it manually in Gmod Options.

**Q:** Bodygroups?
**A:** Set objects as "toggleable" and "shown by default" in the Gmod Visibility List.

### Second Life

**Q:** What export format?
**A:** DAE (Collada)

**Q:** Any special requirements?
**A:** Follow Second Life's specific upload requirements for avatars.

---

## Material & Shader Questions

### My materials have no colors after baking!

- Ensure materials use **Principled BSDF** shader
- Check that **Use Nodes** is enabled in material properties
- Verify textures are connected in the shader editor

### I get "No Principled BSDF" warnings!

Tuxedo works best with Principled BSDF. Other shaders may bake incorrectly. Convert your materials to Principled BSDF before baking.

### Can I use custom shaders?

Tuxedo expects Principled BSDF. Custom shader nodes may not bake correctly. Convert to standard materials first.

### Multiple Principled BSDF warning?

Each material should have only one Principled BSDF node connected to the Material Output. Multiple BSDFs can cause unpredictable results.

---

## Export & Unity Questions

### How do I import to Unity?

1. Drag the entire platform folder into Unity Assets
2. Select the FBX file
3. Configure rig as Humanoid
4. Create material and assign textures
5. See [Quick Start Guide](Quick-Start) for detailed steps

### My textures are too large in Unity!

Adjust import settings for each texture:
- Use appropriate compression (Normal Quality, High Quality for Emission)
- Set max size as needed
- Enable Crunch Compression (except ASTC on Quest)

### Emission doesn't show in Unity!

In your Unity material:
1. Check the **Emission** checkbox
2. Set **Emission Color** to white (#FFFFFF)
3. Assign your emission texture

### Normal map looks wrong in Unity!

- Make sure texture type is set to **Normal Map**
- Check **Create from Grayscale** is unchecked
- Try enabling **Invert Green Channel** in Tuxedo if still wrong

---

## Advanced Questions

### Can I use UVPackmaster?

Yes! Tuxedo supports UVPackmaster 2 and 3. It will use it automatically if installed for better UV packing.

### What are twist bones?

Twist bones add realism to limb rotation. See the Tools panel to generate them automatically. [Learn more about twist bones](https://github.com/feilen/tuxedo-blender-plugin/wiki/5-Minute-Twistbones).

### Can I add props without extra draw calls?

Yes! Use **Prop Bone Handling** in Advanced Platform Options to create bone-capable props that don't add draw calls.

### What is Animation Weighting?

It preserves areas affected by shapekeys during decimation, ensuring animated parts don't get over-decimated.

### Can I bake multiple LODs?

Yes! Enable **Use LODs** in Advanced Platform Options and configure each LOD level.

---

## Error Messages

### "Ensure they have Use Nodes checked"

Enable **Use Nodes** in the material properties for all materials.

### "Materials do not use Principled BSDF"

Convert your materials to use Principled BSDF shader nodes.

### "No material assigned"

Every mesh object needs at least one material slot with a material assigned.

### "Scale not applied"

Select all objects, press **Ctrl+A** > **All Transforms**.

### "Too many UV maps"

Blender supports maximum 6 UV maps per object. Remove unused ones.

### "Using CPU" but GPU selected

Configure GPU in Edit > Preferences > System > Cycles Render Devices.

---

## Performance & Best Practices

### How can I make baking faster?

1. **Enable GPU baking** (biggest impact!)
2. Lower resolution for test bakes
3. Use Draft Quality for previews
4. Disable AO and Projected Lighting
5. Reduce decimation target

### What should I do before baking?

- ✅ Save your project
- ✅ Apply all transforms (Ctrl+A > All Transforms)
- ✅ Run Remove Doubles
- ✅ Ensure materials use Principled BSDF
- ✅ Check all objects are visible
- ✅ Use Shade Smooth

### Best settings for Quest optimization?

```
Resolution: 2048x2048
Decimation: 10,000 tris (Good)
Passes: Diffuse, Normal, AO (pre-baked)
UV: Prioritize Face enabled
Material Groups: Consider splitting face/body
```

### Should I use Ambient Occlusion?

**Yes** if:
- Model is mostly static pose
- You want extra depth and realism
- You're okay with slightly longer bake time

**No** if:
- Model animates heavily
- Parts deform significantly
- Bake time is critical

---

## Getting Help

### Where can I get support?

- [Troubleshooting Page](Troubleshooting)
- [Discord Server](https://discord.neoneko.xyz/)
- [GitHub Issues](https://github.com/teamneoneko/Unofficial-Tuxedo-Blender-Plugin/issues)

### How do I report a bug?

Open an issue on [GitHub](https://github.com/teamneoneko/Unofficial-Tuxedo-Blender-Plugin/issues) with:
- Blender version
- Tuxedo version
- Steps to reproduce
- Error messages
- Screenshots if relevant

### Can I contribute?

Yes! We welcome pull requests on GitHub. See our repository for contribution guidelines.

---

**Still have questions?** Join our [Discord](https://discord.neoneko.xyz/) for community support!
