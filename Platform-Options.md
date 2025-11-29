# Platform Options

Platform Options control the settings for each export target you're baking. Each platform can have different decimation targets, export formats, and optimization settings.

## Accessing Platform Options

In the **Tuxedo Bake** panel:
1. View the **Platform List** in the main panel
2. Click a platform to select it
3. Settings for that platform appear below
4. Switch between tabs (GENERAL, PASSES, ADVPLAT, etc.) to see all options

## Platform List Management

### Adding Platforms

**Manual Method:**
1. Click the **Add** button below the platform list
2. A new platform appears with default settings
3. Name it and configure as needed

**Auto-Detect Method:**
1. Click any Auto-Detect button:
   - Auto-Detect Desktop
   - Auto-Detect Quest
   - Auto-Detect Gmod
   - Auto-Detect Second Life
   - Auto-Detect All
2. Platforms are created automatically with optimal settings

### Removing Platforms

1. Select the platform in the list
2. Click the **Delete** button
3. Platform and its settings are removed

### Platform Properties

When a platform is selected, you can configure:

#### Name
- Custom name for this platform
- Appears in output folder name
- Examples: "Desktop", "Quest Good", "Gmod Phong"

#### Export Format
- **FBX** - Unity, Unreal Engine, general use
- **DAE** - Second Life, some engines
- **GMOD** - Garry's Mod (.QC and .SMD files)
- **SECONDLIFE** - Second Life specific export

#### Use Decimation
- Enable to reduce polygon count
- See below for decimation settings

## Decimation Settings

### Max Tris

**Controls:** Target triangle count after decimation

**When to use:** Almost always for optimization

**Recommended targets:**

**VRChat Quest:**
- Excellent: 7,500 tris
- Good: 10,000 tris
- Medium: 15,000 tris
- Poor: 20,000 tris (max before avatars are hidden by default)

**VRChat Desktop:**
- Excellent: 32,000 tris
- Good: 70,000 tris
- No limit, but lower is better for performance

**Garry's Mod:**
- Hard limit: 10,000 tris per mesh
- Tuxedo auto-reduces meshes over 9,900
- Total model: Usually under 30,000 tris

**Second Life:**
- Good: 30,000-50,000 tris
- Acceptable: Up to 100,000 tris
- Lower is more considerate to other users

### Remove Doubles

**Controls:** Merges overlapping vertices before decimation

**Default:** Enabled

**When to enable:**
- ✅ Almost always - improves mesh quality
- ✅ Models imported from other software
- ✅ Before any decimation

**When to disable:**
- ❌ Rarely - only if it causes specific issues
- ❌ If you've already cleaned the mesh manually

**What it does:**
- Merges vertices at the same position
- Improves decimation results
- Reduces chance of holes/artifacts
- Eliminates duplicate geometry

### Preserve Seams

**Controls:** Prevents decimation from collapsing UV seam edges

**Default:** Enabled for most presets

**When to enable:**
- ✅ When you want clean UV islands
- ✅ To prevent texture stretching at seams
- ✅ For models with important UV layouts

**When to disable:**
- ❌ If decimation is too conservative
- ❌ To allow more aggressive reduction
- ❌ If UV quality isn't critical

**Visual effect:**
- With: UV islands stay separate, cleaner textures
- Without: More aggressive decimation, possible seam artifacts

## Platform-Specific Settings

### VRChat Desktop

**Typical Configuration:**
```
Name: Desktop
Export Format: FBX
Use Decimation: Yes
Max Tris: 32,000 (Excellent) or 70,000 (Good)
Remove Doubles: Yes
Preserve Seams: Yes
```

**Bake Passes:**
- Diffuse, Normal, Smoothness, Metallic, Emission
- Optional: Ambient Occlusion

**Unity Shader:** Standard or custom PBR shader

### VRChat Quest

**Typical Configuration:**
```
Name: Quest
Export Format: FBX
Use Decimation: Yes
Max Tris: 10,000 (Good) or 7,500 (Excellent)
Remove Doubles: Yes
Preserve Seams: Yes
```

**Bake Passes:**
- Diffuse (with AO pre-multiplied)
- Normal
- Optional: Smoothness

**Unity Shader:** 
- VRChat/Mobile/Bumped Diffuse (Diffuse + Normal)
- VRChat/Mobile/Standard Lite (full PBR)

**Special Notes:**
- Tuxedo automatically creates `questdiffuse` with AO baked in
- Enable GPU Instancing in Unity
- Use ASTC texture compression
- 2048x2048 resolution recommended

### Garry's Mod

**Typical Configuration:**
```
Name: Gmod
Export Format: GMOD
Use Decimation: Yes (usually)
Max Tris: 10,000 per mesh (hard limit)
Remove Doubles: Yes
Preserve Seams: Yes
```

**Special Requirements:**
- Model must be in T-pose (arms perfectly horizontal)
- Requires ValveBiped-compatible skeleton
- Steam library path must be set
- See [Garry's Mod Export](Gmod-Export) for details

**Output:**
- .QC file (compile script)
- .SMD files (model data)
- Textures in VTF-compatible format
- See Gmod Options tab for bodygroups and visibility

### Second Life

**Typical Configuration:**
```
Name: SecondLife
Export Format: SECONDLIFE or DAE
Use Decimation: Yes
Max Tris: 30,000-50,000
Remove Doubles: Yes
Preserve Seams: Yes
```

**Special Notes:**
- Must follow Second Life avatar requirements
- Check SL documentation for material limits
- Physics model may be needed
- Land impact considerations

## Multiple Platforms

### Baking Multiple Platforms Simultaneously

**Advantages:**
- Bake once, export to all platforms
- Consistent UV layout across versions
- Time-efficient (shared baking passes)
- Easy version comparison

**How to set up:**
1. Click Auto-Detect Desktop
2. Click Auto-Detect Quest
3. (Optional) Add more platforms manually
4. Each platform gets its own decimation target
5. Shared bake passes are only computed once
6. Exports happen for all platforms

**Example Multi-Platform Setup:**
```
Platform 1: "Desktop High"
- Max Tris: 32,000
- All PBR passes

Platform 2: "Desktop Good"  
- Max Tris: 70,000
- All PBR passes

Platform 3: "Quest Good"
- Max Tris: 10,000
- Diffuse + Normal only

Platform 4: "Quest Excellent"
- Max Tris: 7,500
- Diffuse + Normal only
```

Result: 4 optimized versions in one bake!

## Export Format Details

### FBX (Filmbox)

**Best for:**
- Unity
- Unreal Engine
- Most game engines
- General 3D software

**Features:**
- Embedded textures (optional)
- Animations preserved
- Bone hierarchy maintained
- Industry standard

### DAE (Collada)

**Best for:**
- Second Life
- Some web platforms
- Open-source projects

**Features:**
- XML-based format
- Cross-platform compatibility
- Open standard

### GMOD (Source Engine)

**Best for:**
- Garry's Mod
- Source Engine games
- Half-Life 2 mods

**Output:**
- .QC compile script
- .SMD model files
- Valve bone naming
- Bodygroup support

**Requires:**
- Steam with Garry's Mod installed
- Source SDK (auto-detected)
- ValveBiped skeleton

### SECONDLIFE

**Best for:**
- Second Life avatars specifically

**Features:**
- Optimized for SL requirements
- Proper bone naming for SL
- Material count considerations

## Performance Considerations

### Decimation Impact

**On bake time:**
- More decimation = slightly longer bake
- Normal map rebake after decimation takes time
- Usually adds 10-20% to total bake time

**On quality:**
- Lower poly count = less geometry detail
- Normal maps preserve visual detail
- Shapekeys may be affected (use Animation Weighting)

**On runtime performance:**
- Fewer triangles = better FPS
- Fewer draw calls (if materials combined)
- Better for VR/mobile platforms

### Platform Count Impact

**On bake time:**
- First platform: 100% time
- Second platform: +20-30% time (mostly export)
- Third platform: +15-20% time
- Shared bake passes only computed once

**On disk space:**
- Each platform creates a folder
- Textures are duplicated per platform
- FBX/DAE/SMD files per platform
- Plan for 50-200MB per platform

## Tips for Optimal Settings

### General Tips:
1. **Use Auto-Detect** - Great starting point
2. **Test with one platform** - Add more after confirming settings
3. **Match decimation to use case** - Quest needs aggressive decimation
4. **Keep Remove Doubles enabled** - Improves quality
5. **Enable Preserve Seams** - Unless decimation is too conservative

### Quest-Specific:
1. Target 10,000 tris for Good rank
2. Use 2048x2048 textures
3. Pre-multiply AO (automatic)
4. Limit to Diffuse + Normal if possible
5. Test with Android build in Unity

### Desktop-Specific:
1. 32,000 tris for Excellent, 70,000 for Good
2. Use 4096x4096 textures
3. Enable all PBR passes
4. Ambient Occlusion adds great depth
5. Don't over-decimate - quality matters

### Gmod-Specific:
1. Strict 10,000 tri per mesh limit
2. Perfect T-pose required
3. ValveBiped bones required
4. Test in-game for animations
5. Check bodygroup visibility

## Common Issues

### Decimation too aggressive
- Increase Max Tris target
- Enable Animation Weighting
- Enable Preserve Seams
- Check shapekeys are preserved

### Decimation too conservative
- Lower Max Tris target
- Disable Preserve Seams temporarily
- Check for duplicate geometry
- Ensure Remove Doubles is enabled

### Export fails
- Check export format is correct
- Verify Steam path (for Gmod)
- Ensure disk space available
- Check file permissions

### Wrong file format
- Verify Export Format setting
- FBX for Unity/Unreal
- GMOD for Source Engine
- DAE for Second Life

---

**Next:** Learn about [Advanced Platform Options](Advanced-Platform-Options) for detailed control over LODs, bones, and texture packing.
