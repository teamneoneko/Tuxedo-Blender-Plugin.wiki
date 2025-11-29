# Baking Overview

This guide explains the complete baking workflow in Tuxedo Blender Plugin, from preparation to final export.

## What is Baking?

Baking is the process of converting complex 3D materials, lighting, and geometry into optimized texture maps. Tuxedo takes your high-quality model and creates a performant version with:
- Combined materials into texture atlases
- High-poly detail preserved in normal maps
- Reduced polygon count (decimation)
- Platform-specific exports (VRChat, Garry's Mod, etc.)

## The Baking Workflow

### Step 1: Preparation

**Before you start baking:**

1. **Save your project** - Tuxedo creates output relative to your `.blend` file
2. **Apply all transforms** - Select All (A) > Ctrl+A > All Transforms
3. **Run Remove Doubles** - Eliminates duplicate vertices
4. **Check materials** - Ensure all use Principled BSDF with nodes enabled
5. **Verify UV maps** - Models should have UV maps (Tuxedo can generate if missing)
6. **Set pose** - Model should be in desired pose (usually T-pose or A-pose)

### Step 2: Configure Baking

**Choose your approach:**

#### Option A: Auto-Detect (Recommended)
1. Click an Auto-Detect button:
   - **Auto-Detect Desktop** - VRChat Desktop settings
   - **Auto-Detect Quest** - VRChat Quest settings
   - **Auto-Detect Gmod** - Garry's Mod settings
   - **Auto-Detect Second Life** - Second Life settings
   - **Auto-Detect All** - Multiple platforms at once

2. Tuxedo automatically:
   - Creates platform configurations
   - Enables appropriate bake passes
   - Sets optimal texture packing
   - Configures decimation targets

#### Option B: Manual Configuration
1. Click **Add Platform** button
2. Name your platform
3. Enable desired [Bake Passes](Bake-Passes)
4. Configure [General Options](General-Options)
5. Set [Platform Options](Platform-Options)
6. Adjust [Advanced Platform Options](Advanced-Platform-Options)

### Step 3: Optional Enhancements

**Recommended additions:**

- **Ambient Occlusion** - Add depth and shadows (not auto-detected)
- **Prioritize Face** - Scale up face UV islands for better detail
- **GPU Baking** - Enable in preferences for 10x speed improvement
- **Material Grouping** - Separate face/body for shapekey optimization

### Step 4: Check Warnings

1. Click the **WARNINGS** tab in Tuxedo panel
2. Address any errors shown:
   - ⚠️ Unapplied scale/rotation
   - ⚠️ Missing materials or nodes
   - ⚠️ Materials without Principled BSDF
   - ⚠️ Objects with too many UV maps

### Step 5: Start Baking

1. Click **Copy and Bake (SLOW!)** button
2. Wait for completion (5-30+ minutes depending on settings)
3. Blender may appear frozen - this is normal
4. Check console (Window > Toggle System Console) for progress

### Step 6: Review Results

**After baking completes:**

1. **New collection appears** - Contains your baked model
2. **Original model preserved** - Remains untouched
3. **Output folder created** - `Tuxedo Bake` in your project directory
4. **Platform folders** - One per platform with FBX/DAE and textures

## Understanding the Process

### What Happens During Baking?

**Phase 1: Duplication (5%)**
- Creates copy of your model
- Preserves original completely

**Phase 2: UV Generation (10-20%)**
- Generates optimized, non-overlapping UV map
- Scales face islands if Prioritize Face enabled
- Uses UVPackmaster if available
- Applies overlap correction

**Phase 3: First Bake - Object Space (20-40%)**
- Bakes high-detail normal map
- Captures original geometry detail
- Uses Object coordinate space

**Phase 4: Decimation (40-50%)**
- Reduces polygon count to target
- Preserves shapekey-affected areas (if Animation Weighting enabled)
- Maintains UV seams (if Preserve Seams enabled)

**Phase 5: Second Bake - Tangent Space (50-90%)**
- Rebakes normal map from decimated mesh
- Converts to Tangent space for game engines
- Bakes all other passes:
  - Diffuse (color)
  - Smoothness/Roughness
  - Metallic
  - Ambient Occlusion (if enabled)
  - Emission
  - Transparency
  - Detail maps

**Phase 6: Post-Processing (90-95%)**
- Applies sharpening
- Applies denoising
- Packs alpha channels
- Creates material setups

**Phase 7: Export (95-100%)**
- Converts bones (Valve for Gmod, etc.)
- Exports FBX/DAE per platform
- Saves all texture maps
- Organizes into platform folders

## Output Structure

```
YourProject/
├── YourProject.blend
└── Tuxedo Bake/
    ├── Desktop/
    │   ├── Desktop.fbx
    │   ├── Desktop_diffuse.png
    │   ├── Desktop_normal.png
    │   ├── Desktop_metallic.png
    │   └── Desktop_emission.png
    ├── Quest/
    │   ├── Quest.fbx
    │   ├── Quest_diffuse.png
    │   ├── Quest_questdiffuse.png (with AO)
    │   └── Quest_normal.png
    └── Gmod/
        ├── Gmod.qc (compile script)
        ├── Gmod.smd
        ├── Gmod_diffuse.png
        └── Gmod_normal.png
```

## Texture Naming Convention

Tuxedo uses a consistent naming scheme:

- `[PlatformName]_diffuse.png` - Base color/albedo
- `[PlatformName]_questdiffuse.png` - Diffuse with AO pre-multiplied (Quest)
- `[PlatformName]_normal.png` - Normal map
- `[PlatformName]_metallic.png` - Metallic + packed channels
- `[PlatformName]_emission.png` - Emission map
- `[PlatformName]_detail.png` - Detail mask (advanced)

## Bake Time Estimates

**Typical times (with GPU):**

| Complexity | Resolution | With AO | Without AO |
|------------|-----------|---------|------------|
| Simple (5k tris, 3 materials) | 2048 | 8-12 min | 5-8 min |
| Average (20k tris, 10 materials) | 2048 | 15-25 min | 10-15 min |
| Complex (50k tris, 20 materials) | 4096 | 30-60 min | 20-35 min |
| Very Complex (100k+ tris) | 4096 | 60-120 min | 40-80 min |

**CPU baking is 5-10x slower!** Always use GPU if available.

## Optimization Tips

### For Faster Baking:

1. **Enable GPU** - Biggest speed improvement
2. **Lower resolution** - Use 2048 for tests, 4096 for final
3. **Disable AO** - Slowest pass by far
4. **Disable Projected Lighting** - Very slow
5. **Use Draft Quality** - For test bakes only
6. **Bake one platform** - Remove extras for tests

### For Better Quality:

1. **Higher resolution** - 4096 for Desktop, 2048 for Quest
2. **Enable Sharpen** - Recovers lost detail
3. **Enable Denoise** - Removes graininess (with AO)
4. **Prioritize Face** - 2x-3x scale for facial detail
5. **Use GPU** - Better sampling quality
6. **Disable Draft Quality** - For final bakes

### For Smaller Files:

1. **Lower resolution** - 2048 or 1024
2. **Fewer passes** - Only what you need
3. **Pack alpha channels** - Auto-detect does this
4. **Pre-multiply AO** - Automatic on Quest
5. **Use compression** - In Unity/game engine

## Common Baking Scenarios

### Scenario 1: VRChat Desktop + Quest

**Goal:** High quality Desktop, performant Quest

**Setup:**
```
1. Click Auto-Detect Desktop
2. Click Auto-Detect Quest
3. Enable Ambient Occlusion
4. Enable Prioritize Face (2.5x)
5. Resolution: 4096 (Desktop will use this)
6. Quest platform: Set max tris to 10,000
7. Bake!
```

**Result:** Two versions optimized for each platform

### Scenario 2: Garry's Mod Player Model

**Goal:** Source Engine compatible model

**Setup:**
```
1. Click Auto-Detect Gmod
2. Check Warnings tab - fix T-pose if needed
3. Set Steam library path if needed
4. Enable Prioritize Face
5. Resolution: 2048
6. Bake!
```

**Result:** .QC, .SMD files ready to compile

### Scenario 3: Quick Test Bake

**Goal:** Fast preview to test settings

**Setup:**
```
1. Use Auto-Detect for your platform
2. Resolution: 1024 or 2048
3. Enable Draft Quality
4. Disable Ambient Occlusion
5. Remove extra platforms
6. Bake!
```

**Result:** Fast preview in 5-10 minutes

### Scenario 4: Maximum Quality Show Model

**Goal:** Best possible quality, not for VR

**Setup:**
```
1. Manual platform or Auto-Detect Desktop
2. Resolution: 4096 or 8192
3. Enable all relevant passes
4. Enable Ambient Occlusion
5. Enable Projected Diffuse Light
6. Enable Projected Emission
7. Prioritize Face: 3.0x
8. High decimation target or no decimation
9. Bake!
```

**Result:** Stunning quality, large files

## Troubleshooting Bakes

### Bake Fails Immediately
- Check you saved your project
- Fix errors in Warnings tab
- Ensure materials use nodes

### Bake Takes Too Long
- Enable GPU baking
- Lower resolution
- Disable AO and Projected passes

### Results Look Wrong
- Check UV Overlap Correction setting
- Apply scale/rotation to objects
- Ensure Principled BSDF is used

See [Troubleshooting](Troubleshooting) for detailed solutions.

## Best Practices

### Do:
- ✅ Save project first
- ✅ Apply all transforms
- ✅ Use Auto-Detect for quick setup
- ✅ Enable GPU baking
- ✅ Check Warnings tab
- ✅ Use Shade Smooth
- ✅ Test with Draft Quality first
- ✅ Enable AO for static models

### Don't:
- ❌ Bake without saving
- ❌ Forget to apply scale/rotation
- ❌ Use CPU for large bakes
- ❌ Ignore warning messages
- ❌ Use AO on heavily animated areas
- ❌ Skip test bakes on complex models

## Next Steps

After understanding the workflow:
- Learn about [Bake Passes](Bake-Passes) in detail
- Configure [General Options](General-Options)
- Understand [Platform Options](Platform-Options)
- Explore [Advanced Platform Options](Advanced-Platform-Options)

---

**Ready to bake?** Follow the [Quick Start Guide](Quick-Start) for your first bake!