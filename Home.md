# Tuxedo Blender Plugin - Wiki

Welcome to the official documentation for the **Tuxedo Blender Plugin** for Blender 5.0+!

> **Note:** This is the unofficial version of Tuxedo, maintained by the Neoneko team. The original plugin was abandoned, and we've revived it to support modern Blender versions.

## What is Tuxedo Blender Plugin?

Tuxedo is a powerful tool designed to bake and optimize character models for various game engines. It specializes in creating super-performant avatars from complex starting models by automatically generating optimized texture atlases, reducing material counts, decimating geometry, and supporting multiple export platforms simultaneously.

Tuxedo supports exporting to:
- **VRChat** (Desktop and Quest)
- **Garry's Mod** (with proper bone conversion)
- **Second Life**
- **General FBX/DAE** exports

## Current Version Support

**Supported Blender Version:** Blender 5.0+

> ⚠️ **Important:** We only support Blender 5.0 and above. This is an unofficial version that has been updated from the original abandoned project.

## Quick Links

### Getting Started
- [Installation](Installation) - How to install Tuxedo Blender Plugin for Blender 5.0+
- [Quick Start Guide](Quick-Start) - Get baking in 5 minutes

### Interface Guides
- [Baking Overview](Baking) - Understanding the baking workflow
- [Bake Passes](Bake-Passes) - Diffuse, Normal, AO, and other texture passes
- [General Options](General-Options) - Resolution, UV generation, and optimization settings
- [Platform Options](Platform-Options) - Export settings for different platforms
- [Advanced Platform Options](Advanced-Platform-Options) - Decimation, LODs, and bone management
- [Garry's Mod Export](Gmod-Export) - Specific settings for Source Engine export
- [Tools Panel](Tools) - Decimation, twist bones, and utility tools
- [Face Tracking](Face-Tracking) - Generate facial tracking shapekeys from visemes

### Help & Support
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [FAQ](FAQ) - Frequently asked questions

## Key Features

### Core Baking Features
- **Multi-Platform Support** - Bake for Desktop, Quest, Garry's Mod, and Second Life simultaneously
- **Material Atlasing** - Combine all materials into one optimized texture atlas
- **Smart Decimation** - Reduce polygon count while preserving shapekeys and details
- **Normal Map Preservation** - Bake high-poly details onto low-poly models
- **PBR Workflow** - Support for all major PBR texture passes

### Advanced Features
- **Ambient Occlusion Baking** - Add realistic shadows and depth
- **Projected Lighting** - Bake emission as projected light for "fake realtime" effects
- **Eye Prioritization** - Automatically scale eye UV islands for extra detail
- **UV Overlap Correction** - Automatic unmirror and reproject options
- **Bone-Capable Props** - Add props without extra draw calls (VRChat)
- **Twist Bone Generation** - Automatic twist bone creation for realistic limb rotation

### Garry's Mod Features
- **Valve Bone Conversion** - Automatic conversion to ValveBiped skeleton
- **Player Model Export** - Generate proper Garry's Mod player models
- **Bodygroup Support** - Create toggleable parts
- **Polygon Limits** - Automatic enforcement of Garry's Mod mesh limits

### Optimization Tools
- **Animation Weighting** - Preserve shapekey-affected areas during decimation
- **Smart UV Generation** - Automatic non-overlapping UV maps with UVPackmaster support
- **Face Prioritization** - Scale face UV islands for better detail
- **Material Grouping** - Control which materials bake together

## Quick Feature Comparison

| Feature | Tuxedo | Cats |
|---------|--------|------|
| **Primary Focus** | Baking & Optimization | Import & Preparation |
| **Texture Baking** | ✅ Advanced | ❌ |
| **Multi-Platform Export** | ✅ (VRC, GMod, SL) | ❌ |
| **Material Atlasing** | ✅ | ✅ (via Material Combiner) |
| **Model Import** | ❌ | ✅ (MMD, XNALara, etc.) |
| **Eye Tracking** | ❌ | ✅ |
| **Viseme Tools** | ✅ (Face Tracking) | ✅ |
| **Armature Merging** | ❌ | ✅ |

> **Tip:** Tuxedo and Cats complement each other! Use Cats to import and prepare your model, then use Tuxedo to bake and optimize it for export.

## Community & Support

- **Official Website:** [tuxedo.neoneko.xyz](https://tuxedo.neoneko.xyz/)
- **GitHub Repository:** [Unofficial-Tuxedo-Blender-Plugin](https://github.com/teamneoneko/Unofficial-Tuxedo-Blender-Plugin)
- **Discord:** [Join](https://discord.neoneko.xyz/) our community for support and discussions
- **Sister Project:** [Cats Blender Plugin](https://github.com/teamneoneko/Cats-Blender-Plugin-Unofficial-)

## Contributing

We welcome contributions! If you'd like to help improve Tuxedo, feel free to submit a pull request on our GitHub repository.

## About This Version

This wiki is specifically for the **Unofficial Tuxedo Blender Plugin** which supports **Blender 5.0 and above only**.

### Why This Exists

The original Tuxedo Blender Plugin was abandoned and no longer worked with modern Blender versions. The Neoneko team (who also maintain Cats Blender Plugin) has taken over development to:
- Update the plugin for Blender 5.0+ compatibility
- Fix bugs and improve stability
- Maintain compatibility with modern workflows
- Provide ongoing support and updates

### Why Blender 5.0 Only?

We've focused our development efforts on Blender 5.0+ to:
- Take advantage of the latest Blender features and improvements
- Maintain cleaner, more maintainable code
- Provide better performance and stability
- Focus support resources on a single, modern platform

If you're using an older version of Blender, please upgrade to Blender 5.0 to use this plugin.

---

**Last Updated:** November 29, 2025 | **Plugin Version:** 1.1.0 | **Blender Version:** 5.0.0+
