# Installation Guide

This guide will help you install Tuxedo Blender Plugin for Blender 5.0+.

#### If you have been told to follow these instructions and have clearly not, your issue will be closed, no ifs and no buts.

## Requirements

### Required Software
- **Blender 5.0 or above**
  - Download from [blender.org](https://www.blender.org/download/)
  - We recommend using the official download from blender.org or Steam version. We do not support any other versions.

### Python Dependencies
- If you have a custom Python installation that Blender uses, ensure **NumPy** is installed

> ⚠️ **Windows Store Users:** While Tuxedo may work on Windows Store versions of Blender, no official support will be provided if issues arise. We recommend downloading Blender directly from blender.org.

> ℹ️ **Linux Users:** WE DO NOT SUPPORT LINUX PACKAGE MANAGER VERSIONS. THESE ARE NOT OFFICIAL AND GENERALLY DO NOT USE BLENDER'S INCLUDED PYTHON VERSION. THIS IS NOT SUPPORTED BY BLENDER THEMSELVES OR BY US. WE ALSO DO NOT SUPPORT THE SNAP AND FLATPAK VERSIONS OF BLENDER.

## Installation Steps

### Step 1: Download Tuxedo Blender Plugin

Get the latest version of Tuxedo for Blender 5.0+ from:
- **Official Website:** [tuxedo.neoneko.xyz](https://tuxedo.neoneko.xyz/)
- **GitHub Releases:** [Latest Release](https://github.com/teamneoneko/Unofficial-Tuxedo-Blender-Plugin/releases)

> 📝 **Important:** Download the ZIP file and **do NOT extract it**. Blender's extension system requires the original ZIP file.

> 📝 **Important:** Ensure you **DON'T** have the original Tuxedo Blender Plugin installed. Both plugins conflict with each other. Ensure to restart Blender if you did have other versions of Tuxedo installed beforehand.

### Step 2: Install via Blender's Extension System

1. Open **Blender 5.0** or above
2. Go to **Edit > Preferences**
3. Select the **Extensions** tab (Blender 4.2+ uses Extensions instead of Add-ons)
4. Click **Install from Disk** (the down arrow icon in the top right)
5. Navigate to where you downloaded the Tuxedo ZIP file
6. Select the file and click **Install from Disk**

### Step 3: Enable the Extension

After installation, Tuxedo should enable automatically. If it doesn't:

1. Find **'Unofficial Tuxedo Blender Plugin'** in the extensions list
   - Use the search box to quickly find it by typing "tuxedo"
2. Enable the extension by checking the box next to its name

### Step 4: Verify Installation

To verify that Tuxedo is installed correctly:

1. Open the **3D Viewport**
2. Press **N** to open the sidebar (if not already open)
3. Look for the **'Tuxedo'** tab in the sidebar
4. Click it to access all Tuxedo tools

You should see three main panels:
- **Welcome Panel** - Basic information
- **Tools Panel** - Decimation and utility tools
- **Tuxedo Bake Panel** - The main baking interface

## Optional Dependencies

Some features in Tuxedo work better with additional plugins:

### UVPackmaster (for better UV packing)
Highly recommended for optimal texture atlas generation.
- **Commercial Plugin:** [UVPackmaster 3](https://gumroad.com/l/uvpackmaster3) (paid)
- **Alternative:** UVPackmaster 2 (free version may still work)
- **Installation:** Follow the same extension installation process
- **What it does:** Provides much more efficient UV island packing than Blender's default

### Cycles Render Engine
Required for baking (should be included with Blender by default).
- **Installation:** Usually comes with Blender
- **GPU Acceleration:** Highly recommended! Go to Edit > Preferences > System and enable CUDA, OptiX, or Metal depending on your GPU

## Configuring GPU Acceleration (Highly Recommended)

Baking can be very slow without GPU acceleration. To enable it:

1. Go to **Edit > Preferences**
2. Select the **System** tab
3. Under **Cycles Render Devices**, select your GPU backend:
   - **NVIDIA:** Use **OptiX** (recommended) or **CUDA**
   - **AMD:** Use **HIP**
   - **Intel Arc:** Use **oneAPI**
   - **Apple Silicon:** Use **Metal**
4. Check the box next to your GPU
5. Close preferences
6. In the Tuxedo Bake panel, set **Bake Device** to **GPU**

## Troubleshooting Installation

### Extension doesn't appear after installation

- Check if it's enabled in the Extensions preferences
- Verify you downloaded the correct version for Blender 5.0+
- **Restart Blender completely** - this is often required for extensions to fully load

### Error messages during installation

- Make sure you're using Blender 5.0 or above
- Check that the ZIP file is not corrupted (try re-downloading)
- Verify you have write permissions to the Blender extensions folder

### Tuxedo tab doesn't show in the sidebar

- Press **N** to toggle the sidebar visibility
- Check if the extension is actually enabled in preferences
- Look in the Blender console (Window > Toggle System Console) for any error messages

### Previously installed an older version

> ⚠️ **Important:** If you've previously installed any version of Tuxedo, please **restart Blender** before installing the new version to ensure a clean installation.

### "No Cycles Addon" warning

- Cycles should be included with Blender by default
- If missing, reinstall Blender from the official website
- Check Extensions preferences to see if Cycles is disabled

### "Using CPU" warning despite selecting GPU

- Your GPU compute backend may not be configured
- Go to Edit > Preferences > System > Cycles Render Devices
- Select your GPU backend and check the box next to your GPU
- Restart Blender

## Upgrading from Older Versions

If you're upgrading from Tuxedo for older Blender versions:

1. **Remove the old version** first (if installed as an add-on)
   - Go to Edit > Preferences > Add-ons (or Extensions)
   - Find the old Tuxedo installation
   - Click the remove button
2. **Restart Blender**
3. Follow the installation steps above for the new version

## Next Steps

After successful installation:
- Check out the [Quick Start Guide](Quick-Start) to bake your first model
- Read the [Baking Overview](Baking) to understand the workflow
- Visit the [FAQ](FAQ) if you have questions
- Join our [Discord](https://discord.neoneko.xyz/) for community support

## Recommended Workflow: Using Tuxedo with Cats

Tuxedo and Cats Blender Plugin complement each other perfectly:

1. **Use Cats** to:
   - Import models (MMD, XNALara, Source, etc.)
   - Fix armature hierarchies
   - Set up eye tracking and visemes
   - Merge armatures and attach meshes

2. **Use Tuxedo** to:
   - Bake all materials into optimized texture atlases
   - Decimate geometry while preserving detail
   - Export to multiple platforms simultaneously
   - Add ambient occlusion and advanced lighting

> **Pro Tip:** Install both plugins for the ultimate Blender avatar creation workflow!

---

**Need Help?** Join our [Discord](https://discord.neoneko.xyz/) community or check the [Troubleshooting](Troubleshooting) page for common issues.