# Tools Panel

The Tools Panel provides utility features for model preparation, decimation, and optimization that are separate from the main baking workflow.

## Accessing the Tools Panel

1. Open the **3D Viewport**
2. Press **N** to open the sidebar
3. Click the **Tuxedo** tab
4. Scroll to find the **Tools** panel (appears above the Bake panel)

## Smart Decimation

### Overview

Smart Decimation reduces polygon count while intelligently preserving shapekeys and important details. Unlike platform-based decimation during baking, this tool lets you decimate independently for testing or preparation.

### Settings

#### Animation Weighting

**Controls:** Protects areas affected by shapekeys during decimation

**Toggle:** Enable/Disable checkbox

**When enabled:**
- Areas with shapekey deformation are protected
- Face and animated parts retain more detail
- Body and static areas decimate more aggressively
- Results in better preserved animations

**Weighting Factor:**
- Range: 0.0 to 1.0
- 0.0 = No protection (uniform decimation)
- 0.5 = Balanced protection (recommended)
- 1.0 = Maximum protection (very conservative)

**Include Shapekeys:**
- When enabled: Analyzes all shapekeys
- When disabled: Only vertex group weights are considered
- Recommended: Enable for models with visemes/expressions

#### Remove Doubles

**Controls:** Merges duplicate vertices before decimation

**Default:** Enabled (recommended)

**Why enable:**
- Improves decimation quality
- Eliminates hidden duplicate geometry
- Prevents holes and artifacts
- Results in cleaner mesh

**When to disable:**
- Rarely - only if it causes specific issues
- If you've already manually cleaned the mesh

### Decimation Presets

Quick-access buttons for common decimation targets:

#### Auto Decimate: Good
**Target:** 70,000 triangles
**Use for:**
- VRChat Desktop (Good rank)
- General purpose optimization
- Balanced quality/performance

#### Auto Decimate: Excellent  
**Target:** 32,000 triangles
**Use for:**
- VRChat Desktop (Excellent rank)
- High quality with good performance
- Most desktop avatars

#### Auto Decimate: Quest
**Target:** 10,000 triangles
**Use for:**
- VRChat Quest (Good rank)
- Mobile platforms
- Maximum optimization

### Custom Triangle Count

**Max Tris Field:** Enter custom target triangle count

**How to use:**
1. Set desired triangle count
2. Enable/configure other options
3. Click **Smart Decimate** button

### Running Smart Decimation

**Steps:**
1. Select your model objects (or select armature to include all children)
2. Configure decimation settings
3. Click **Smart Decimate** button
4. Wait for processing
5. Check results

**What happens:**
- Duplicate of model is created
- Original is hidden (preserved)
- Decimated version is shown
- Shapekeys are preserved
- UV maps are maintained

**Undoing:**
- Delete decimated version
- Unhide original
- Or use Blender's Undo (Ctrl+Z)

### Preserve Objects

**Object List:** Shows all meshes in scene

**Purpose:** Exclude specific objects from decimation

**How to use:**
1. Find object in list
2. Check box to preserve (no decimation)
3. Unchecked objects will be decimated

**Use cases:**
- Preserve hair (often needs specific poly flow)
- Protect accessories with low poly count already
- Keep objects with special shapekey setups

**Note:** Warning message appears: "This feature will not work if baking" - Smart Decimation is for standalone use, not during bake workflow.

---

## Twist Bones

### What Are Twist Bones?

Twist bones add realism to arm and leg rotation by preventing the "candy wrapper" effect where limbs twist unrealistically.

**Without twist bones:**
- Arms twist all at once
- Unrealistic rotation distribution
- Mesh wrapping artifact

**With twist bones:**
- Rotation distributed across limb
- Natural muscle deformation
- Realistic movement

### Twist Bone Tutorial

**Tutorial Button:** Opens comprehensive guide

Click **Twist Bone Tutorial** to open the [5-Minute Twistbones Wiki](https://github.com/feilen/tuxedo-blender-plugin/wiki/5-Minute-Twistbones)

### Generate Twist Bones

**Button:** Generate Twist Bones for Limbs

**What it does:**
- Automatically creates twist bones for arms and legs
- Adds appropriate bone constraints
- Sets up weight painting
- Ready to use immediately

**Requirements:**
- Model must have standard humanoid armature
- Arm bones: Upper Arm, Lower Arm (Forearm), Hand
- Leg bones: Thigh, Calf, Foot

**Generated bones:**
- Upper arm twist bones (1-2 per arm)
- Forearm twist bones (1-2 per arm)
- Optionally: Thigh and calf twist bones

### Upper Arm Twist Option

**Toggle:** Generate twist bones for upper arms

**Default:** Enabled

**When enabled:**
- Adds twist bones to upper arm (shoulder to elbow)
- Most visible improvement
- Highly recommended

**When disabled:**
- Skips upper arm twist bones
- Generates only forearm twist (if that option is enabled)
- Use if: Model already has upper arm twist bones

**Recommended:** Keep enabled for best results

---

## Repair Shapekeys

### Purpose

Fixes common shapekey issues that occur during modeling and editing:
- Shapekeys not updating correctly
- Basis shape doesn't match current mesh
- Shapekeys appear broken or distorted
- Shape key drivers not working

### How It Works

**Repair Process:**
1. Analyzes mesh topology
2. Rebuilds shapekey data structure
3. Fixes broken vertex indices
4. Updates basis shape
5. Recalculates all shape deltas

**When to use:**
- After importing models from other software
- When shapekeys stop working correctly
- After editing basis mesh
- If shape keys appear distorted

**What it fixes:**
- Broken shape key indices
- Mismatched vertex counts
- Corrupted shapekey data
- Out-of-sync basis shapes

### Using Repair Shapekeys

**Method 1: Active Object**
1. Select object with shapekey issues
2. Click **Repair Shapekeys** button
3. Active object's shapekeys are repaired

**Method 2: All Meshes**
1. Don't select anything (or select armature)
2. Click **Repair Shapekeys** button
3. All meshes with shapekeys are repaired

**Processing:**
- May take a moment for complex meshes
- Progress shown in console
- Original data is backed up automatically

**After repair:**
- Test shapekeys by adjusting values
- Verify all shapes work correctly
- Save your file

---

## Attach Clothes

### Purpose

Automatically weight-paints clothing/accessories to match a body mesh, making them move correctly with the armature.

### How It Works

Uses Data Transfer to copy vertex weights from one mesh (body) to others (clothing/accessories) based on nearest surface point.

**The process:**
1. Identifies source mesh (active object)
2. Finds target meshes (selected objects)
3. Creates empty vertex groups if needed
4. Transfers weights from source to targets
5. Sets up armature modifiers
6. Parents to armature

### Requirements

**Source Mesh (Active):**
- Must be selected last (active = orange outline)
- Must have Armature modifier
- Must have proper weight painting
- Usually the body/base mesh

**Target Meshes (Selected):**
- Selected before source mesh
- Can have different topology
- Don't need existing weights
- Usually clothing, accessories, hair

**Armature:**
- Must exist in scene
- Must be same armature source uses
- Bones don't need to be selected

### Using Attach Clothes

**Step-by-step:**

1. **Select clothing objects** (clothes, accessories, props)
   - Shift+Click each item
   - Can select multiple at once

2. **Select body mesh last** (this becomes active)
   - Active object = orange outline
   - This is the source of weights

3. **Click Attach Clothes** button

4. **Wait for processing**
   - Each object processed individually
   - Progress shown in status bar

5. **Test results**
   - Pose armature
   - Check clothing follows correctly
   - Adjust if needed

### Error Messages

**"Select at least two meshes":**
- Need source mesh + at least one target
- Select more objects

**"Active object has no Armature modifier":**
- Source mesh must have armature modifier
- Select body mesh last (as active)

**"No armature found":**
- Source mesh's armature modifier points to deleted/missing armature
- Fix armature reference

### Tips for Best Results

**Before using:**
- ✅ Body should be well weight-painted
- ✅ Clothing should fit closely to body
- ✅ Remove any existing armature modifiers from clothing
- ✅ Apply scale to all objects

**After using:**
- May need manual weight paint touchups
- Check problematic areas (joints, edges)
- Test with various poses
- Use Weight Paint mode to refine

**Common issues:**
- Clothing too far from body: Transfer may fail
- Complex shapes: May need manual adjustment
- Overlapping geometry: May cause artifacts

### Advanced: SRanipal Labels

**What it is:** List of face tracking shapekey names used by Vive Facial Tracker and SRanipal

**Used by:** Face Tracking tools (see [Face Tracking](Face-Tracking))

**Labels included:**
- Eye tracking shapes (blink, squeeze, wide, etc.)
- Jaw shapes (open, left, right, forward)
- Mouth shapes (funnel, pucker, smile, etc.)
- Lip shapes (upper, lower, left, right)
- Cheek and nose shapes

**Not directly user-facing** - used internally by Face Tracking panel

---

## Workflow Integration

### Typical Workflow

**Preparation:**
1. Import model
2. **Attach Clothes** to weight-paint accessories
3. **Repair Shapekeys** if needed
4. **Generate Twist Bones** for realism

**Testing:**
5. **Smart Decimate** to test polygon targets
6. Check animation quality
7. Adjust decimation settings

**Final Bake:**
8. Use Tuxedo Bake panel
9. Configure platforms
10. Bake with optimized settings

### When to Use Tools Panel vs Bake Panel

**Tools Panel (Standalone):**
- Preparing model before baking
- Testing decimation settings
- Adding twist bones to improve rig
- Fixing shapekey issues
- Weight-painting clothes

**Bake Panel (Integrated):**
- Final optimization with textures
- Multi-platform export
- Texture atlas generation
- Complete workflow from prep to export

**Use both!** Tools Panel prepares, Bake Panel finalizes.

---

## Tips & Best Practices

### Smart Decimation:
- Test with Draft Quality first in Bake panel
- Use Animation Weighting for characters with faces
- Higher weighting = better shapekeys, less decimation
- Check results in various poses

### Twist Bones:
- Add before weight painting
- Test with arm/leg rotation
- Enable "Upper Arm Twist" for best results
- Works with both VRChat and general rigs

### Repair Shapekeys:
- Use after importing problematic models
- Safe to run multiple times
- Always backup before running
- Test all shapekeys after repair

### Attach Clothes:
- Source mesh (body) must be active (last selected)
- Works best when clothing fits closely
- May need manual touchups
- Use Weight Paint mode to refine

---

**Related Pages:**
- [Baking Overview](Baking) - Complete baking workflow
- [Quick Start Guide](Quick-Start) - Getting started
- [Advanced Platform Options](Advanced-Platform-Options) - Decimation during bake
- [Face Tracking](Face-Tracking) - Facial shapekey generation