# Quick Start Guide

Get your model baked and optimized in just a few minutes! This guide covers the most common use case: baking a model for VRChat.

## Prerequisites

- Tuxedo Blender Plugin installed ([Installation Guide](Installation))
- A model loaded in Blender with materials and textures
- Your project saved as a `.blend` file (important!)

> ⚠️ **Important:** You MUST save your project before baking. Tuxedo creates output files relative to your `.blend` file location.

## Quick Start: 5-Minute Bake

### Step 1: Prepare Your Model

1. Make sure your model is visible in the viewport
2. Ensure all objects have materials assigned
3. If your model has mirrored UVs or overlapping islands, you may want to enable **UV Overlap Correction** later

### Step 2: Open Tuxedo Panel

1. In the **3D Viewport**, press **N** to open the sidebar
2. Click the **Tuxedo** tab
3. Scroll down to the **Tuxedo Bake** panel

### Step 3: Use Auto-Detect

Tuxedo can automatically detect which texture passes your model needs:

1. Click one of the **Auto-Detect** buttons:
   - **Auto-Detect All** - Detects for all platforms
   - **Auto-Detect Desktop** - Optimizes for VRChat Desktop
   - **Auto-Detect Quest** - Optimizes for VRChat Quest
   - **Auto-Detect Second Life** - For Second Life export
   - **Auto-Detect Gmod** - For Garry's Mod export

2. Tuxedo will automatically:
   - Create platform configurations
   - Enable necessary bake passes
   - Set up optimal texture packing

> **Recommended:** Use **Auto-Detect Desktop** and **Auto-Detect Quest** if you want both versions.

### Step 4: Optional - Enable Ambient Occlusion

Auto-detect doesn't enable Ambient Occlusion (it's too situational), but it's highly recommended for adding depth:

1. In the Tuxedo Bake panel, find the **Bake Passes** section (or click the **PASSES** tab)
2. Enable **Ambient Occlusion**
3. Enable **Set eyes to full brightness** to prevent dark eye sockets

### Step 5: Configure GPU (First Time Only)

For much faster baking:

1. Go to **Edit > Preferences > System**
2. Under **Cycles Render Devices**, select your GPU backend (CUDA, OptiX, HIP, or Metal)
3. Check the box next to your GPU
4. In Tuxedo Bake panel, set **Bake Device** to **GPU**

### Step 6: Start Baking

1. Click the big **Copy and Bake (SLOW!)** button
2. Wait for the bake to complete (this may take 5-30 minutes depending on complexity)
3. A new collection will appear with your baked model

### Step 7: Check the Results

After baking completes:

1. Your original model remains untouched
2. A new collection appears with the baked version
3. Look in your project folder for a `Tuxedo Bake` directory containing:
   - Exported FBX/DAE files
   - All generated textures
   - Organized by platform name

## What Happens During Baking?

Tuxedo performs these operations automatically:

1. **Duplicates your model** - Original stays safe
2. **Generates optimized UVs** - Creates non-overlapping UV layout
3. **Bakes all textures** - Combines materials into texture atlases
4. **Decimates geometry** - Reduces polygon count (if enabled)
5. **Bakes normal maps** - Preserves high-poly detail on low-poly mesh
6. **Exports to platforms** - Creates FBX/DAE files for each platform
7. **Organizes output** - Puts everything in neat folders

## Importing to Unity (VRChat)

### For Desktop:

1. Locate the `Tuxedo Bake/[Platform Name]` folder in your project directory
2. Drag the entire folder into your Unity Assets
3. Find the FBX file and configure it:
   - **Rig** tab: Set to **Humanoid**, click **Configure** and map bones
4. Create a new Material:
   - Shader: **Standard** (or your preferred desktop shader)
5. Drag textures to material slots:
   - **Albedo**: `*_diffuse.png`
   - **Normal Map**: `*_normal.png`
   - **Metallic**: `*_metallic.png` (set Metallic and Smoothness sliders to 1)
   - **Emission**: `*_emission.png` (enable emission, set color to white)
6. Apply material to model
7. Copy avatar components from your old avatar (use Pumkin's Avatar Tools)
8. Upload!

### For Quest:

1. In Unity, go to **VRChat SDK > Show Control Panel**
2. Click **Switch to Android Platform**
3. Import the Quest folder contents
4. Create a new Material:
   - For Diffuse + Normal: **VRChat/Mobile/Bumped Diffuse**
   - For full PBR: **VRChat/Mobile/Standard Lite**
   - Enable **GPU Instancing** (important for performance)
5. Drag textures to slots:
   - **Albedo**: `*_questdiffuse.png` (if AO was baked) or `*_diffuse.png`
   - **Normal Map**: `*_normal.png`
   - Other maps as needed
6. Apply material and upload

## Common Adjustments

### My baked model has wrong colors or gray areas

- Make sure you ran **Remove Doubles** before baking
- Some materials may not use nodes - enable "Use Nodes" in material properties
- Check that materials use **Principled BSDF** shader

### Islands are too small or priorities are wrong

- Apply scale to all objects: Select All > **Ctrl+A** > **All Transforms**
- Check object scales in the outliner

### Normal map looks wrong or sharp

- Apply rotation to objects: **Ctrl+A** > **All Transforms**
- Enable **Shade Smooth** on all objects

### UV islands are overlapping themselves

- Set **Overlap Correction** to **Unmirror** or **Reproject** in General Options

### Baking is too slow

- Enable GPU baking in preferences (see Step 5)
- Lower the **Resolution** (try 2048 instead of 4096)
- Disable passes you don't need

## Next Steps

Now that you've completed your first bake, learn more about:

- [Bake Passes](Bake-Passes) - Understanding each texture pass
- [General Options](General-Options) - Fine-tune resolution, UVs, and optimization
- [Platform Options](Platform-Options) - Export settings for different platforms
- [Advanced Platform Options](Advanced-Platform-Options) - Decimation, LODs, and bone handling
- [Tools Panel](Tools) - Additional utility tools
- [Garry's Mod Export](Gmod-Export) - Specific guide for Source Engine

## Tips for Best Results

### Before Baking:
- ✅ Save your project as a `.blend` file
- ✅ Apply all transforms (scale, rotation) to objects
- ✅ Run Remove Doubles on meshes
- ✅ Ensure all materials use nodes and Principled BSDF
- ✅ Check that objects are visible (not hidden)
- ✅ Use Shade Smooth for best normal map results

### Optimization:
- For Quest: Target 7,500-10,000 triangles
- For Desktop: Target 32,000-70,000 triangles
- Enable Ambient Occlusion for better depth
- Use Eye Prioritization for better facial detail
- Enable GPU baking for 5-10x speed improvement

### Export:
- Check texture import settings in Unity (see [Recommended Texture Settings](Baking#recommended-texture-settings))
- Use Kaiser mip map filtering for best quality
- Enable GPU instancing on Quest materials
- Set appropriate compression (Normal Quality for most, High Quality for Emission)

---

**Need Help?** Check the [Troubleshooting](Troubleshooting) page or join our [Discord](https://discord.neoneko.xyz/)!