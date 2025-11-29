# Garry's Mod Export

This guide covers everything you need to know about exporting models to Garry's Mod using Tuxedo Blender Plugin.

## Overview

Garry's Mod (Gmod) uses the Source Engine, which has specific requirements for models. Tuxedo handles the complex process of converting your model to Source Engine format, including:

- ValveBiped bone conversion
- T-pose validation
- Source Engine material setup (.VMT files)
- QC script generation
- Bodygroup configuration
- Polygon limit enforcement

## Quick Start

### Basic Gmod Export

1. Load your model in Blender
2. Click **Auto-Detect Gmod** (or **Auto-Detect Gmod Phong**)
3. Check the **Warnings** tab - fix any issues
4. Click **Copy and Bake**
5. Find output in `Tuxedo Bake/[YourPlatformName]/`

## Requirements

### Model Requirements

**Skeleton:**
- Must have VRChat-compatible or ValveBiped-compatible bones
- Minimum required bones: Head, Spine, Arms, Legs
- See [Required Bones](#required-bones) section

**T-Pose:**
- Arms must be perfectly horizontal (180° angle)
- Check Warnings tab for specific bones that are off
- See [T-Pose Requirements](#t-pose-requirements) section

**Polygons:**
- Maximum 10,000 triangles per mesh (hard engine limit)
- Tuxedo auto-reduces meshes over 9,900 tris
- Total model usually under 30,000 tris

**Materials:**
- Must use Principled BSDF
- Textures should be power-of-two dimensions (512, 1024, 2048)
- Source supports: Diffuse, Normal, Specular/Phong

### Software Requirements

**Required:**
- Blender 5.0+
- Tuxedo Blender Plugin
- Steam with Garry's Mod installed

**Auto-Detected:**
- Steam library path
- Source SDK location
- Garry's Mod installation

## Gmod-Specific Settings

### Accessing Gmod Options

In the **Tuxedo Bake** panel:
1. Select your Gmod platform
2. Click the **GMOD** tab (game controller icon)
3. Configure Gmod-specific options

### Steam Library Path

**What it is:** Path to your Steam installation containing Garry's Mod

**Auto-Detection:**
- Windows: Usually `C:/Program Files (x86)/Steam/`
- Linux: Usually `~/.local/share/Steam/` or `~/.steam/steam/`
- Mac: Usually `~/Library/Application Support/Steam/`

**Manual Setup:**
1. Click the folder icon next to Steam Library field
2. Navigate to your Steam folder
3. Select the folder containing `steamapps`

**If not found:**
- Install Garry's Mod through Steam
- Verify Garry's Mod is installed
- Set path manually

### Model Name

**Controls:** The name of your player model in Gmod

**Format:** Lowercase, no spaces, alphanumeric only

**Examples:**
- `my_character`
- `player_model`
- `custom_avatar`

**Where it's used:**
- Output folder name
- .QC file references
- In-game model path: `models/player/[name].mdl`

### Gender Setting

**Controls:** Whether the model uses male or female reference skeleton

**Options:**
- **Male** - Uses `reference_male.smd`
- **Female** - Uses `reference_female.smd`

**Why it matters:**
- Affects default animations
- Determines which animation set is used
- Impacts hit boxes

**Which to choose:**
- Usually matches character design
- Both work for any model
- Test in-game if unsure

### Bodygroups (Visibility List)

**What are bodygroups:**
- Toggleable parts of your model
- Can be shown/hidden in-game
- Examples: Hats, glasses, accessories, clothing layers

**Configuring:**
1. Scroll to **Gmod Visibility List**
2. Each mesh object is listed
3. Configure two settings:

**Is Toggleable:**
- Enable: Part can be toggled on/off
- Disable: Part is always present

**Shown by Default:**
- Enable: Part is visible when model spawns
- Disable: Part is hidden when model spawns

**Example Setup:**
```
Body: Not toggleable, shown by default
Clothing: Toggleable, shown by default
Hat: Toggleable, not shown by default
Glasses: Toggleable, not shown by default
```

**In-Game Usage:**
- Right-click model in spawn menu
- Select bodygroups
- Toggle parts on/off

## Required Bones

Tuxedo automatically converts standard humanoid bones to ValveBiped naming:

### Essential Bones

**Must Have:**
- `ValveBiped.Bip01_Pelvis` (Hips)
- `ValveBiped.Bip01_Spine` (Spine)
- `ValveBiped.Bip01_Spine1` (Chest)
- `ValveBiped.Bip01_Spine4` (Upper Chest)
- `ValveBiped.Bip01_Neck1` (Neck)
- `ValveBiped.Bip01_Head1` (Head)

**Arms (Left & Right):**
- `ValveBiped.Bip01_L_Clavicle` (Left Shoulder)
- `ValveBiped.Bip01_L_UpperArm` (Left Arm)
- `ValveBiped.Bip01_L_Forearm` (Left Elbow)
- `ValveBiped.Bip01_L_Hand` (Left Wrist)
- (Mirror for right: _R_)

**Legs (Left & Right):**
- `ValveBiped.Bip01_L_Thigh` (Left Leg)
- `ValveBiped.Bip01_L_Calf` (Left Knee)
- `ValveBiped.Bip01_L_Foot` (Left Ankle)
- `ValveBiped.Bip01_L_Toe0` (Left Toe)
- (Mirror for right: _R_)

### Finger Bones (Optional but Recommended)

**Each hand should have:**
- Thumb: Finger0, Finger01, Finger02
- Index: Finger1, Finger11, Finger12
- Middle: Finger2, Finger21, Finger22
- Ring: Finger3, Finger31, Finger32
- Pinkie: Finger4, Finger41, Finger42

**Format:** `ValveBiped.Bip01_L_Finger[digit][segment]`

**Why include fingers:**
- More realistic hand poses
- Better animations
- Player expression
- Worth the extra bones

### Bone Conversion

**Automatic Conversion:**
Tuxedo recognizes these bone names and converts automatically:
- VRChat humanoid bones (hips, spine, chest, etc.)
- Mixamo bones
- Common rigging conventions

**Check Warnings Tab:**
- Shows missing bones
- Lists bones that couldn't be converted
- Fix before baking!

## T-Pose Requirements

### Why T-Pose Matters

Garry's Mod expects models in a specific T-pose:
- Arms perfectly horizontal (180° angle)
- Legs straight down
- Hands forward (palms down)
- No rotation on arm bones

### Checking T-Pose

**Warnings Tab:**
1. Select your Gmod platform
2. Click **Warnings** tab
3. Look for T-Pose errors
4. Example: `"ValveBiped.Bip01_L_UpperArm: T-Pose error 5.2°"`

**What the numbers mean:**
- 0.0° = Perfect (arms exactly horizontal)
- 0.0-1.0° = Excellent (barely noticeable)
- 1.0-3.0° = Acceptable (minor issues)
- 3.0-10.0° = Noticeable (animations may look off)
- 10.0°+ = Bad (will cause problems)

### Fixing T-Pose Issues

**Method 1: Rotate Bones**
1. Enter Pose Mode on armature
2. Select problem bones (check Warnings for names)
3. Rotate until arms are horizontal:
   - Left arm: Rotate around Z-axis to 180°
   - Right arm: Rotate around Z-axis to 0° (or 180°, depends on rig)
4. Apply Pose as Rest Pose
5. Return to Object Mode

**Method 2: Use Reference**
1. Import Gmod reference skeleton:
   - File in Tuxedo: `assets/garrysmod/reference_male.smd`
2. Match your armature to reference
3. Adjust bone rotations
4. Delete reference when done

**Method 3: Fix in Blender**
1. Select armature
2. Go to Pose Mode
3. Pose > Apply > Apply Pose as Rest Pose
4. This makes current pose the new "rest"

**Verify Fix:**
- Check Warnings tab again
- T-pose errors should be gone or minimal

## Material Setup

### Phong vs Non-Phong

**Phong (Specular Highlights):**
- More realistic lighting
- Shiny materials
- Recommended for most models
- Use **Auto-Detect Gmod Phong**

**Non-Phong (Flat):**
- Matte materials
- Simpler look
- Slightly more performant
- Use **Auto-Detect Gmod**

### Texture Requirements

**Format:**
- PNG or TGA recommended
- Power-of-two dimensions: 512x512, 1024x1024, 2048x2048
- Source Engine converts to VTF format automatically

**Maps Supported:**
- **BaseTexture:** Diffuse/color map (required)
- **BumpMap:** Normal map (optional)
- **PhongExponentTexture:** Specular map (with phong)
- **PhongMask:** Controls phong intensity (with phong)

**Tuxedo Output:**
- `[modelname]_diffuse.png` - Base texture
- `[modelname]_normal.png` - Normal map
- `[modelname]_specular.png` - Specular (if phong)

### VMT Files

**What are VMT files:**
- Valve Material Type
- Text files describing material properties
- Generated automatically by Tuxedo

**Contents:**
```
"VertexLitGeneric"
{
    "$basetexture" "models/player/[name]/[name]_diffuse"
    "$bumpmap" "models/player/[name]/[name]_normal"
    "$phong" "1"
    "$phongexponent" "20"
    "$phongboost" "0.5"
    "$halflambert" "1"
}
```

**Generated automatically** - no manual editing needed!

## Output Files

### What Tuxedo Creates

After baking, you'll find in `Tuxedo Bake/[PlatformName]/`:

**Model Files:**
- `[name].qc` - Compile script
- `[name]_ref.smd` - Reference skeleton
- `[name]_mesh.smd` - Geometry data
- `[name]_physics.smd` - Collision mesh

**Texture Files:**
- `[name]_diffuse.png`
- `[name]_normal.png`
- `[name]_specular.png` (if phong)

**Material Files:**
- `[name].vmt` - Material definition

### Compiling for Gmod

**Option 1: Tuxedo Auto-Compile (Recommended)**
- Tuxedo automatically compiles if Steam is detected
- Output: `models/player/[name]/[name].mdl`
- Ready to use in-game!

**Option 2: Manual Compile**
1. Locate Crowbar or Studiomdl
2. Drag .QC file onto Crowbar
3. Click Compile
4. Output appears in Gmod folders

**Option 3: Command Line**
```bash
studiomdl.exe [path/to/name.qc]
```

### Installing in Garry's Mod

**Compiled files go to:**
```
GarrysMod/garrysmod/models/player/[name]/
GarrysMod/garrysmod/materials/models/player/[name]/
```

**Addon Structure (for sharing):**
```
your_addon/
├── addon.json
├── models/
│   └── player/
│       └── [name]/
│           └── [name].mdl, .phy, .vvd, .vtx
└── materials/
    └── models/
        └── player/
            └── [name]/
                ├── [name]_diffuse.vtf
                ├── [name]_normal.vtf
                └── [name].vmt
```

## Testing in Garry's Mod

### Spawning Your Model

1. Launch Garry's Mod
2. Start a singleplayer game
3. Open spawn menu (Q)
4. Click "Player Models" tab
5. Find your model in the list
6. Click to spawn

### Testing Checklist

**Visual:**
- ✅ Model looks correct
- ✅ Textures are applied
- ✅ No missing polygons
- ✅ Normals facing correct direction

**Animations:**
- ✅ Walks correctly
- ✅ Arms swing naturally
- ✅ Legs bend properly
- ✅ No weird twisting

**Bodygroups:**
- ✅ Toggleable parts work
- ✅ Right-click shows bodygroups menu
- ✅ Hiding/showing works correctly

**Collisions:**
- ✅ Physics mesh matches visual
- ✅ Doesn't fall through floor
- ✅ Bullet hits register

### Common Issues

**Model doesn't appear:**
- Check console for errors
- Verify files are in correct folders
- Ensure .MDL, .VVD, .PHY, .VTX all present

**Animations broken:**
- Check T-pose was correct
- Verify bone names are ValveBiped
- Test reference skeleton

**Textures missing:**
- Check .VMT file paths
- Verify .VTF files exist
- Check material folder location

**Physics broken:**
- Generate physics model in Advanced Options
- Verify collision mesh exported
- Check .PHY file exists

## Polygon Limits

### Hard Limits

**Per Mesh:**
- Maximum: 10,000 triangles (Source Engine limit)
- Recommended: Under 9,500 for safety
- **Tuxedo auto-reduces meshes over 9,900**

**Total Model:**
- No hard limit
- Recommended: 20,000-30,000 total
- Consider server performance
- Other players need to download your model

### Handling Limit Exceeded

**If mesh exceeds 10,000 tris:**

**Option 1: Tuxedo Auto-Reduce (Automatic)**
- Tuxedo detects meshes over 9,900
- Automatically decimates to 9,500
- Preserves detail with normal maps
- No action needed!

**Option 2: Split Mesh (Manual)**
1. Select oversized mesh
2. Edit Mode > Select half
3. Separate (P > Selection)
4. Now two meshes under limit

**Option 3: Aggressive Decimation**
1. Enable decimation on platform
2. Set max tris to 20,000 or lower
3. Let Tuxedo handle reduction

### Optimizing for Gmod

**Best Practices:**
- Target 5,000-8,000 tris per mesh
- Total model under 30,000 tris
- Use normal maps to fake detail
- Combine similar materials
- Remove hidden faces
- Optimize bodygroups (hidden until toggled)

## Troubleshooting

### Bake Fails

**"No Steam Install Found":**
- Install Garry's Mod through Steam
- Set Steam library path manually
- Verify Gmod is installed

**T-Pose Errors:**
- Check Warnings tab for specific bones
- Rotate arms to horizontal
- See [T-Pose Requirements](#t-pose-requirements)

**Missing Bones:**
- Check Warnings tab
- Ensure required bones present
- Rename bones to match ValveBiped

### Export Issues

**Compile Fails:**
- Check .QC file for errors
- Verify all .SMD files present
- Look for special characters in names
- Ensure paths don't have spaces

**Model is Black In-Game:**
- Check .VMT file paths
- Verify textures were converted to .VTF
- Ensure materials folder is correct

**Animations Don't Work:**
- Verify T-pose was correct
- Check bone names are ValveBiped
- Test with reference animations
- Ensure bone hierarchy is correct

### Performance Issues

**Model Lags Server:**
- Reduce polygon count
- Optimize textures (smaller sizes)
- Remove unnecessary bodygroups
- Test on populated server

**Download Takes Forever:**
- Compress textures
- Remove unused materials
- FastDL server recommended for sharing

## Advanced Topics

### Custom Animations

**Adding Custom Animations:**
1. Export animations from Blender as .SMD
2. Reference in .QC file
3. Recompile model
4. Sequences appear in-game

**Animation Requirements:**
- Must use ValveBiped bones
- Frame rate usually 30 FPS
- Looping animations need matching first/last frames

### Faceposing

**Adding Faceposing:**
1. Create facial shapekeys in Blender
2. Tuxedo converts to flexes
3. Controllable in Gmod with face poser

**Common Flexes:**
- Phonemes (visemes)
- Emotions (smile, frown)
- Eye blinks

### Multi-Skin Support

**Creating Multiple Skins:**
1. Create material variations
2. Add to .QC as skins
3. Cycle in-game with context menu

**Skin Format in .QC:**
```
$texturegroup "skins"
{
    { "skin1_diffuse" "skin1_normal" }
    { "skin2_diffuse" "skin2_normal" }
}
```

## Resources

### Helpful Links

- [Valve Developer Community](https://developer.valvesoftware.com/)
- [Source Engine Model Specs](https://developer.valvesoftware.com/wiki/Model)
- [Garry's Mod Wiki](https://wiki.facepunch.com/)

### Tools

- **Crowbar** - Model decompiler/compiler
- **VTFEdit** - Texture converter
- **GCFScape** - Source file browser

### Example Models

Tuxedo includes reference models:
- `assets/garrysmod/reference_male.smd`
- `assets/garrysmod/reference_female.smd`

Study these for proper bone setup!

---

**Next Steps:**
- Return to [Platform Options](Platform-Options)
- Learn about [Advanced Platform Options](Advanced-Platform-Options)
- Check [Troubleshooting](Troubleshooting) for issues
