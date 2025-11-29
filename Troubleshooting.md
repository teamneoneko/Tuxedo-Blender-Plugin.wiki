# Troubleshooting

This page covers common issues and their solutions when using Tuxedo Blender Plugin.

## Before You Start

Always check these first:

1. ✅ Using **Blender 5.0 or above**
2. ✅ Tuxedo is **enabled** in Extensions preferences
3. ✅ Project is **saved** as a `.blend` file
4. ✅ All transforms are **applied** (Ctrl+A > All Transforms)
5. ✅ Check the **Warnings** tab in Tuxedo panel

---

## Installation Issues

### Extension doesn't appear after installation

**Symptoms:** Can't find Tuxedo after installing

**Solutions:**
1. Check Extensions preferences (Edit > Preferences > Extensions)
2. Search for "tuxedo" - ensure it's checked/enabled
3. **Restart Blender** (very important!)
4. Re-download the ZIP file (may be corrupted)
5. Verify you're using Blender 5.0 or newer

### Can't find the Tuxedo tab

**Symptoms:** Sidebar doesn't show Tuxedo tab

**Solutions:**
1. Press **N** to open/toggle the sidebar
2. Check that Tuxedo is enabled in Extensions
3. Look for console errors: Window > Toggle System Console
4. Restart Blender
5. Try disabling and re-enabling the extension

### "No Cycles Addon" warning

**Symptoms:** Warning message about missing Cycles

**Solutions:**
1. Cycles should be included with Blender by default
2. Check Extensions preferences - Cycles may be disabled
3. Reinstall Blender from official blender.org
4. If using Linux package manager version - **not supported**, download from blender.org

---

## Baking Failures

### Bake fails immediately

**Symptoms:** Bake button does nothing or errors immediately

**Solutions:**
1. **Save your project first!** (most common issue)
2. Check Warnings tab for critical errors
3. Ensure all materials have "Use Nodes" enabled
4. Verify all objects have materials assigned
5. Check console (Window > Toggle System Console) for error messages
6. Try removing one platform at a time to isolate the issue

### Bake crashes Blender

**Symptoms:** Blender freezes or crashes during bake

**Solutions:**
1. Lower the **Resolution** (try 2048 or 1024)
2. Disable **Ambient Occlusion** (memory intensive)
3. Disable **Projected Lighting** (very intensive)
4. Close other programs to free RAM
5. If using GPU: Check if GPU drivers are up to date
6. Try CPU baking instead if GPU crashes
7. Check if you have enough disk space

### Bake takes forever

**Symptoms:** Bake runs for hours without completing

**Solutions:**
1. **Enable GPU baking:**
   - Edit > Preferences > System > Cycles Render Devices
   - Select GPU backend (CUDA/OptiX/HIP/Metal)
   - Check your GPU
   - Set Bake Device to GPU in Tuxedo
2. Lower resolution for test bakes
3. Use **Draft Quality** for preview
4. Disable **Ambient Occlusion** (slowest pass)
5. Disable **Projected Lighting** (very slow)
6. Reduce **Decimation** target (fewer polygons = faster)

### "Using CPU" warning but GPU is selected

**Symptoms:** Still using CPU despite selecting GPU

**Solutions:**
1. Edit > Preferences > System
2. Cycles Render Devices section
3. Set compute device type (CUDA, OptiX, HIP, or Metal)
4. **Check the box** next to your GPU
5. Restart Blender
6. Verify GPU shows in Tuxedo panel dropdown

---

## Texture Issues

### Textures are all gray or wrong colors

**Symptoms:** Baked textures show gray, black, or wrong colors

**Solutions:**
1. **Run Remove Doubles** before baking (duplicate vertices cause issues)
2. Ensure materials use **Principled BSDF** shader
3. Check that **Use Nodes** is enabled for all materials
4. Verify textures are connected to Principled BSDF inputs
5. Try **Unmirror** or **Reproject** for UV Overlap Correction
6. Check that objects aren't all the same material accidentally

### Textures are blurry

**Symptoms:** Baked textures lack detail or look blurred

**Solutions:**
1. Increase **Resolution** (try 4096x4096)
2. Enable **Sharpen**
3. Enable **Prioritize Face** if face is blurry
4. Ensure original textures are high quality
5. Check that UV islands aren't too small
6. Apply scale to objects (Ctrl+A > All Transforms)
7. Try **Reproject** if islands are tiny

### Textures are noisy/grainy

**Symptoms:** Baked textures have visible noise or grain

**Solutions:**
1. Enable **Denoise**
2. Disable **Draft Quality**
3. Increase Cycles samples (in Cycles settings)
4. Use GPU for better sampling
5. Check that lights aren't too harsh in the scene
6. Reduce **Projected Light Opacity** if using that

### UV islands are wrong size

**Symptoms:** Some parts get huge space, others are tiny

**Solutions:**
1. **Apply scale** to all objects: Ctrl+A > All Transforms
2. Check object scale values in properties (should be 1.0, 1.0, 1.0)
3. Ensure **Generate UVMap** is enabled
4. Use **Prioritize Face** to scale face up
5. Adjust material grouping if needed

---

## UV & Geometry Issues

### UV islands are overlapping themselves

**Symptoms:** Textures look wrong, shading artifacts, normal maps broken

**Solutions:**
1. Set **UV Overlap Correction** to **Unmirror** (if mirrored UVs)
2. Set **UV Overlap Correction** to **Reproject** (if severely broken)
3. Ensure **Generate UVMap** is enabled
4. Check original UVs aren't self-intersecting
5. Try lowering **Unwrap Angle** if using Reproject

### Normal map looks completely wrong

**Symptoms:** Model shading is inverted, sharp, or facing wrong directions

**Solutions:**
1. **Apply rotation** to objects: Ctrl+A > All Transforms (most common!)
2. Ensure **Generate UVMap** is enabled
3. Try enabling **Invert Green Channel** in Advanced Options
4. Use **Shade Smooth** on objects (not Shade Flat)
5. Check **Preserve Custom Normals** if using custom normals
6. Set UV Overlap Correction to Unmirror or Reproject

### Sharp seams in baked textures

**Symptoms:** Visible lines where UV islands meet

**Solutions:**
1. Increase **Resolution**
2. Ensure **Generate UVMap** is enabled
3. Enable **Preserve Seams** in Platform Options
4. Check that original UVs don't have gaps
5. Use **Reproject** to regenerate clean UVs
6. In Unity, ensure texture filtering is not set to Point

### Objects have no texture detail at all

**Symptoms:** Entire objects are flat color

**Solutions:**
1. Object may not have a UV map - enable **Generate UVMap**
2. Check object has a material assigned
3. Verify material is in the material grouping list
4. Ensure object is visible (not hidden)
5. Check **Ignore Hidden Objects** setting
6. Verify object actually has texture (not solid color material)

---

## Decimation Issues

### Model looks broken after decimation

**Symptoms:** Mesh collapses, holes appear, weird geometry

**Solutions:**
1. Enable **Animation Weighting** to preserve shapekey areas
2. Enable **Preserve Seams** to maintain UV boundaries
3. Lower decimation target (decimate less aggressively)
4. Use **Smart Decimation** from Tools panel instead
5. Ensure **Normal** pass is enabled (preserves visual detail)
6. Check original model doesn't have broken geometry

### Shapekeys don't work after baking

**Symptoms:** Visemes, expressions broken or distorted

**Solutions:**
1. Use **Smart Decimation** instead of platform decimation
2. Enable **Animation Weighting**
3. Enable **Animation Weighting Include Shapekeys**
4. Don't decimate too aggressively (higher tri count)
5. Check shapekeys worked before baking
6. Ensure shapekeys aren't being cleaned up (check Cleanup Shapekeys setting)

### Decimation creates holes or gaps

**Symptoms:** Missing faces, see-through areas after decimation

**Solutions:**
1. Enable **Preserve Seams**
2. Enable **Remove Doubles** before baking
3. Lower decimation target
4. Check original mesh doesn't have zero-area faces
5. Ensure normals are correct (recalculate normals)

---

## Material & Shader Issues

### "Materials do not use Principled BSDF" warning

**Symptoms:** Warning in Tuxedo panel

**Solutions:**
1. Open Shader Editor
2. For each material, add Principled BSDF node
3. Connect it to Material Output
4. Connect your textures to Principled BSDF inputs
5. Delete old shader nodes if converting from legacy

### "No material assigned" error

**Symptoms:** Can't bake, error about missing materials

**Solutions:**
1. Select object with missing material
2. Go to Material Properties
3. Click **+** to add a material slot
4. Click **New** to create a material
5. Assign it to the mesh
6. Remove empty material slots (- button)

### "Materials do not use nodes" error

**Symptoms:** Error prevents baking

**Solutions:**
1. Select material in Material Properties
2. Check **Use Nodes** checkbox
3. Do this for ALL materials
4. Blender 5.0 should use nodes by default, but check anyway

### Emission doesn't show

**Symptoms:** Glowing parts aren't glowing in baked result

**Solutions:**
1. Ensure **Emission** pass is enabled in Tuxedo
2. Check Emission Strength > 0 in Principled BSDF
3. In Unity: Enable Emission checkbox in material
4. In Unity: Set Emission Color to white (#FFFFFF)
5. Try enabling **Bake Projected Light** for emission

---

## Platform-Specific Issues

### Garry's Mod Errors

**T-Pose errors:**
- Arms must be perfectly horizontal (180° T-pose)
- Check Warnings tab for which bones are off
- Rotate arm bones to be perfectly horizontal
- Use Valve skeleton reference for positioning

**Missing bones:**
- Model needs ValveBiped-compatible skeleton
- Check Warnings tab for missing bones
- Rename bones to match Valve naming
- Or use a proper VRChat-to-Gmod-compatible base

**"No Steam Install Found":**
- Set Steam library path manually in Gmod Options
- Use the folder browser button
- Point to `steamapps/common/GarrysMod`

**Polygon limit exceeded:**
- Each mesh limited to 10,000 tris (hard limit)
- Tuxedo auto-reduces meshes over 9900
- Split large objects into multiple meshes
- Enable decimation for lower counts

### VRChat Quest Issues

**Avatar too large (file size):**
- Lower resolution to 2048x2048
- Disable unnecessary passes
- Use texture compression in Unity
- Check total texture count

**Performance ranking poor:**
- Target 10,000 tris for Good
- Use only necessary texture passes
- Enable GPU Instancing in Unity
- Pre-multiply AO into diffuse (automatic with Quest presets)

**Avatar hidden by default:**
- Over 20,000 tris
- Must decimate more aggressively
- Check VRChat SDK stats

### Unity Import Issues

**Model is huge/tiny:**
- FBX import scale issue
- Check import scale in Unity FBX settings
- Ensure you applied scale in Blender

**Textures are black:**
- Textures may not be in correct folder
- Import entire Tuxedo Bake folder to Unity
- Manually assign textures to material

**Normal map not working:**
- Set texture type to "Normal Map" in Unity
- Uncheck "Create from Grayscale"
- Check "Invert Green Channel" if needed (in Tuxedo or Unity)

---

## Performance Issues

### Blender uses 100% RAM

**Symptoms:** System becomes unresponsive, out of memory errors

**Solutions:**
1. Lower **Resolution** (biggest impact)
2. Close other programs
3. Disable **Ambient Occlusion** (uses lots of RAM)
4. Bake one platform at a time
5. Reduce decimation target (lower final poly count)
6. Restart Blender to clear memory

### GPU runs out of memory

**Symptoms:** Error about insufficient VRAM

**Solutions:**
1. Lower **Resolution**
2. Use CPU baking instead
3. Close other GPU-using programs
4. Disable passes one at a time to find culprit
5. Reduce **Unwrap Angle** (fewer UV islands)

### Export takes very long

**Symptoms:** Bake finishes but export hangs

**Solutions:**
1. Check disk space (exports need room)
2. Fewer platforms = faster export
3. Antivirus may be scanning - add exception
4. SSD is much faster than HDD
5. Check for file permission issues

---

## Warnings Tab Errors

### "Objects do not have scale applied"

**Solution:**
```
1. Select all objects (A)
2. Ctrl+A > All Transforms
3. Rebake
```

### "Objects have too many UV maps"

**Solution:**
- Maximum 6 UV maps per object
- Delete unused UV maps in Object Data Properties
- Keep only what you need

### "Objects have no material"

**Solution:**
- Every object needs at least one material
- Add materials to empty slots
- Remove objects that don't need materials

---

## Getting Help

If you've tried everything and still have issues:

1. Check [GitHub Issues](https://github.com/teamneoneko/Unofficial-Tuxedo-Blender-Plugin/issues) - may already be reported
2. Join [Discord](https://discord.neoneko.xyz/) - community can help
3. Open a bug report with:
   - Blender version
   - Tuxedo version
   - Steps to reproduce
   - Console error messages
   - Screenshots

### Console Output

To get useful error messages:

**Windows:**
- Window > Toggle System Console

**Mac/Linux:**
- Run Blender from terminal to see output

Copy any error messages when reporting issues!

---

## Known Limitations

- **Linux Package Manager Versions:** Not supported - use official blender.org download
- **Windows Store Blender:** May work but not officially supported
- **Snap/Flatpak:** Not supported due to sandboxing issues
- **Very high poly models (>500k tris):** May cause memory issues
- **Extremely high resolution (>8192):** May not fit in VRAM
- **Non-Principled BSDF shaders:** May bake incorrectly

---

**Still stuck?** Join our [Discord](https://discord.neoneko.xyz/) community for help!