# General Options

General Options control the overall baking behavior, UV generation, resolution, and global optimizations. These settings apply to all platforms you're baking for.

## Accessing General Options

In the **Tuxedo Bake** panel:
1. Look for the section tabs at the top
2. Click the **GENERAL** tab (info icon)
3. Adjust settings as needed

## Settings Overview

### Resolution

**Controls:** The width and height of all generated texture maps (in pixels).

**Options:**
- 512x512
- 1024x1024
- 2048x2048
- 4096x4096
- 8192x8192

**Recommendations:**
- **Quest (Good):** 2048x2048 - Good balance of quality and size
- **Quest (Excellent):** 2048-4096 - Higher quality
- **Desktop (Good):** 2048x2048 - Sufficient for most models
- **Desktop (Excellent):** 4096x4096 - High detail

**Considerations:**
- Higher resolution = better quality but larger file sizes and longer bake times
- VRAM usage on Quest is critical - 2048x2048 is usually the sweet spot
- Desktop can handle 4096x4096 easily
- Use 8192 only for extremely detailed close-up models

**File Size Impact:**
```
512x512   = ~300-600KB per texture
1024x1024 = ~600-1.5MB per texture
2048x2048 = ~1.5-3MB per texture
4096x4096 = ~4-8MB per texture
8192x8192 = ~15-30MB per texture
```

---

### Sharpen

**Controls:** Applies sharpening to baked textures to recover detail lost in the baking process.

**Default:** Enabled

**When to enable:**
- ✅ Almost always - helps preserve fine details
- ✅ When textures look slightly blurred after baking

**When to disable:**
- ❌ If you're getting over-sharpened, noisy textures
- ❌ If your source textures are already very sharp

---

### Denoise

**Controls:** Applies denoising to reduce noise in baked textures, especially AO.

**Default:** Enabled

**When to enable:**
- ✅ When baking Ambient Occlusion
- ✅ When using Projected Lighting
- ✅ If you see grainy/noisy textures

**When to disable:**
- ❌ If denoising makes textures look too smooth/blurred
- ❌ When not using AO or projected passes (not needed)

---

### Cleanup Shapekeys

**Controls:** Removes automatically generated shapekeys that Blender creates during various operations.

**Default:** Enabled

**What it removes:**
- Shapekeys ending in `_old`
- Shapekeys named `Reverted`
- Shapekeys ending in `_bake` (always removed)

**When to enable:**
- ✅ Almost always - keeps your shapekey list clean
- ✅ If you have lots of duplicate/reverted shapekeys

**When to disable:**
- ❌ If you intentionally named shapekeys with these suffixes

---

### Apply Current Shapekey Mix

**Controls:** Bakes the current shapekey values into the basis shape, making them permanent.

**Default:** Disabled

**When to enable:**
- ✅ If you have "body shape" shapekeys you want always active
- ✅ To merge multiple active shapekeys into the base mesh
- ✅ To improve performance (fewer active shapekeys = better)

**When to disable:**
- ❌ If you want to preserve all shapekeys for animation
- ❌ If shapekeys are all at 0.0 (default state)

**Example use case:**
- You have a "Thick Body" shapekey at 0.5 that defines your character's build
- Enable this to make it the new basis, so it's not evaluated at runtime

---

### Ignore Hidden Objects

**Controls:** Whether to include hidden objects in the bake.

**Default:** Enabled

**When to enable:**
- ✅ Almost always - you probably hid things for a reason
- ✅ When testing with parts of your model hidden

**When to disable:**
- ❌ If you accidentally hid something that should be baked

---

### Generate UVMap

**Controls:** Creates a new, optimized, non-overlapping UV map for baking.

**Default:** Enabled (almost always necessary)

**When to enable:**
- ✅ Almost always! Required for proper normal map baking
- ✅ If your current UVs overlap or are mirrored
- ✅ When using multiple materials (they'll be packed into one UV space)

**When to disable:**
- ❌ Only if you have a perfect, non-overlapping UV map already
- ❌ If you want to use a custom UV map (use "Manual" overlap correction instead)

**Sub-options when enabled:**

#### Prioritize Face

**Controls:** Scales up the face area UV islands to give them more texture space.

**Scale Factor:** 1.0-5.0 (higher = more texture detail for face)

**When to enable:**
- ✅ For character avatars where facial detail matters
- ✅ When facial expressions are important
- ✅ For VRChat avatars (faces are often seen close-up)

**When to disable:**
- ❌ For non-character models
- ❌ If face doesn't need extra detail
- ❌ If model has no face

**Recommended scale:** 2.0-3.0 for most characters

#### Optimize Solid Materials

**Controls:** Special optimization for materials that are a single solid color.

**When available:** Only when:
- ❌ NOT using Ambient Occlusion
- ❌ NOT using Decimation
- ❌ NOT using Normal maps

**When to enable:**
- ✅ If you have large single-color areas (solid color clothing)
- ✅ When trying to maximize texture space for detailed areas

**When to disable:**
- ❌ Usually not available due to other settings
- ❌ If all your materials have textures/detail

#### UV Overlap Correction

**Controls:** Method used to fix overlapping or mirrored UV islands.

**Options:**

**None**
- No correction applied
- Use when: Your UVs are already perfect and non-overlapping
- Warning: Will cause issues with normal baking if UVs actually overlap

**Unmirror**
- Separates mirrored UV islands
- Use when: Your model uses mirrored UVs (left/right symmetry)
- Best for: Most character models with symmetrical UVs
- Pros: Fast, preserves existing UV layout mostly
- Cons: Doubles texture usage for symmetrical parts

**Reproject**
- Completely regenerates UVs using Smart UV Project
- Use when: UVs are a mess, heavily overlapping, or non-existent
- Best for: Problem models, imported models with bad UVs
- Pros: Always works, creates valid UVs from nothing
- Cons: Loses original UV layout, may create more seams

**Manual**
- Uses a UV map you've named "Target" for baking
- Use when: You have specific UV requirements
- Best for: Advanced users with custom UV layouts
- Requires: A UV map named exactly "Target"

**Unwrap Angle** (Reproject only)
- Controls how aggressive the reprojection is
- Lower angle = more seams, better fitted islands
- Higher angle = fewer seams, potentially stretched islands
- Default: 66 degrees
- Range: 1-89 degrees

#### Lock Overlapping Islands (UVPackmaster)

**Controls:** Prevents UVPackmaster from moving islands that were intentionally overlapped.

**When available:** Only if UVPackmaster 2 or 3 is installed

**When to enable:**
- ✅ If you have intentional overlaps for detail maps
- ✅ When using advanced UV techniques

**When to disable:**
- ❌ Usually - let UVPackmaster optimize freely

---

### Use Draft Quality

**Controls:** Uses lower quality settings for faster test bakes.

**Default:** Disabled

**When to enable:**
- ✅ For quick preview bakes to test settings
- ✅ When iterating on options before final bake
- ✅ To see if bake will work before committing time

**When to disable:**
- ❌ For your final/production bake
- ❌ When quality matters

**What it affects:**
- Lower sampling = faster but noisier
- Reduced bounces = less accurate lighting
- Less denoising = grainier results

---

## Material Grouping

**Location:** Below the General Options section

**Controls:** Which materials get baked together into the same texture atlas.

### How It Works:

1. Tuxedo lists all materials in your model
2. Each material gets assigned a group number (0, 1, 2, etc.)
3. Materials in the same group get baked together
4. Different groups get separate texture sets

### When to Use:

**Single Group (Default - Group 0):**
- ✅ Most avatars - everything baked together
- ✅ Minimizes material count (best for Quest)
- ✅ Simplest setup

**Multiple Groups:**
- ✅ When you need shapekey optimization (see below)
- ✅ For objects that need different texture resolutions
- ✅ When you want certain parts to use separate materials

### Shapekey Optimization:

If your model has many shapekeys (visemes, expressions), you can improve performance by:

1. Group materials by whether they're affected by shapekeys
   - **Group 0:** Body parts NOT affected by shapekeys (body, arms, legs)
   - **Group 1:** Face parts affected by shapekeys (face, mouth, eyes)
2. This allows the game engine to only process shapekeys for relevant materials

**Reload Materials Button:** Click to refresh the list if you've added/removed materials

### Group Override Settings

**Advanced Feature:** Control UV overlap correction per-group

**UV Overlap Correction Override:**
- By default, all groups use the global overlap correction setting
- You can override specific groups to use different methods
- Useful if one part of your model needs Reproject while others need Unmirror

**To Create Override:**
1. Select a material in the list
2. Note its group number
3. Click "Override Group X Settings"
4. Adjust UV Overlap Correction for that group

---

## Platform List

**Location:** Below Material Grouping

**Controls:** Which platforms you're baking for (Desktop, Quest, Gmod, etc.)

**Operations:**
- **Add** - Create a new platform configuration
- **Delete** - Remove a platform
- **Select** - Click a platform to edit its settings

**Each platform has:**
- Name (customize it!)
- Decimation settings
- Export format (FBX, DAE, GMOD, SECONDLIFE)
- Platform-specific options

See [Platform Options](Platform-Options) for details.

---

## Warnings Section

**Location:** In the **WARNINGS** tab

**Shows:**
- ⚠️ Materials without nodes
- ⚠️ Materials without Principled BSDF
- ⚠️ Objects without materials
- ⚠️ Objects with unapplied scale
- ⚠️ Objects with too many UV maps (>6)
- ⚠️ Missing required bones (for Gmod)
- ⚠️ T-pose issues (for Gmod)

**Fix these before baking for best results!**

---

## Tips for Optimal Settings

### For Quest:
```
Resolution: 2048x2048
Sharpen: ✅ Enabled
Denoise: ✅ Enabled
Generate UVMap: ✅ Enabled
Prioritize Face: ✅ Enabled (2.0-3.0x)
Overlap Correction: Unmirror or Reproject
Material Groups: Consider splitting face/body
```

### For Desktop:
```
Resolution: 4096x4096
Sharpen: ✅ Enabled
Denoise: ✅ Enabled (if using AO)
Generate UVMap: ✅ Enabled
Prioritize Face: ✅ Enabled (2.0-3.0x)
Overlap Correction: Unmirror or Reproject
Material Groups: Usually single group fine
```

### For Garry's Mod:
```
Resolution: 2048x2048
Sharpen: ✅ Enabled
Denoise: ❌ Disabled (usually)
Generate UVMap: ✅ Enabled
Prioritize Face: ✅ Enabled
Overlap Correction: Unmirror
Check Warnings tab for bone issues!
```

---

**Next:** Learn about [Platform Options](Platform-Options) for decimation and export settings.