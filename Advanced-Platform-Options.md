# Advanced Platform Options

Advanced Platform Options provide fine-grained control over decimation behavior, LOD generation, bone handling, texture packing, and material setup for each platform.

## Accessing Advanced Options

In the **Tuxedo Bake** panel:
1. Select a platform from the platform list
2. Click the **ADVPLAT** tab (info icon)
3. Options shown depend on enabled bake passes

## Decimation Options

These options appear when **Use Decimation** is enabled for the platform.

### Animation Weighting

**Controls:** Preserves areas affected by shapekeys during decimation

**Default:** Disabled

**When to enable:**
- ✅ Model has shapekeys (visemes, expressions, body morphs)
- ✅ Want to preserve facial animation quality
- ✅ Certain areas deform significantly

**When to disable:**
- ❌ No shapekeys present
- ❌ Need maximum decimation
- ❌ Shapekeys aren't important

**How it works:**
- Analyzes which vertices are affected by shapekeys
- Reduces decimation in those areas
- Allows more aggressive decimation elsewhere
- Balances quality and polygon count

**Weighting Factor:** (0.0-1.0)
- 0.0 = No weighting (uniform decimation)
- 0.5 = Moderate protection
- 1.0 = Maximum protection for shapekey areas
- Default: 0.5

**Include Shapekeys:**
- When enabled: All shapekeys are analyzed
- When disabled: Only vertex groups influence weighting
- Recommended: Enable for facial animation

**Example:**
```
Without Animation Weighting: Face gets over-decimated, visemes break
With Animation Weighting: Face retains detail, visemes work perfectly
```

---

## LOD (Level of Detail) System

### Use LODs

**Controls:** Generates multiple quality levels for the same model

**When to enable:**
- ✅ Desktop platforms with distance-based quality switching
- ✅ Open-world games
- ✅ Performance-critical applications

**When to disable:**
- ❌ VRChat (doesn't support LODs)
- ❌ Simple scenes
- ❌ Close-up only models

### LOD Configuration

**How to set up:**
1. Enable **Use LODs**
2. Click **Add LOD** to create LOD levels
3. Configure each LOD's decimation target
4. Higher numbers = lower quality / fewer tris

**Typical LOD Setup:**
```
LOD 0 (Main): 32,000 tris (always shown up close)
LOD 1: 16,000 tris (medium distance)
LOD 2: 8,000 tris (far distance)
LOD 3: 4,000 tris (very far)
```

**Distance Thresholds:**
- Set in game engine, not in Tuxedo
- Unity: Configure in LOD Group component
- Unreal: Configure in LOD settings

**Remove LOD:**
- Click **Delete** button to remove last LOD
- Must have at least one LOD

---

## Physics Model

### Use Physics Model

**Controls:** Generates a simplified collision mesh

**When to enable:**
- ✅ Garry's Mod (required for collisions)
- ✅ Games needing physics simulation
- ✅ Ragdoll physics

**When to disable:**
- ❌ VRChat (doesn't use physics meshes)
- ❌ Static display models

### Physics Model LOD

**Controls:** Which LOD level to use for physics mesh

**Options:**
- LOD 0, 1, 2, etc.
- Lower LOD = simpler collision
- Recommended: Use LOD 2 or 3 for physics

**Why separate physics mesh:**
- Physics doesn't need high detail
- Simpler = faster collision detection
- Visual model can be detailed while physics is simple

---

## Bone Management

### Merge Twist Bones

**Controls:** Combines twist bones with their parent bones on export

**Default:** Enabled for Quest

**When to enable:**
- ✅ Quest (doesn't support constraints)
- ✅ Want to reduce bone count
- ✅ Twist bones aren't critical

**When to disable:**
- ❌ Desktop with twist bone constraints
- ❌ Need realistic limb rotation
- ❌ Exporting for non-VR platforms

**What are twist bones:**
- Additional bones for realistic arm/leg rotation
- Prevent "candy wrapper" deformation
- See [Tools Panel](Tools) for generating them

**Effect:**
- Reduces bone count
- Simplifies skeleton
- Slight reduction in animation quality

### Prop Bone Handling

**Controls:** How prop objects are handled during export

**Options:**

**HIDE**
- Props are hidden on export
- Bones remain but geometry is removed
- Use for: Testing without props

**MERGE**
- Props are weight-painted and merged into main mesh
- Adds geometry to main model
- Use for: Permanent attachments

**BONE (VRChat only)**
- Props become bone-toggled objects
- No extra draw calls (VRChat optimization)
- Controlled by shrinking/expanding bones
- Use for: Toggleable accessories

**COPY_ONLY**
- Props are exported as-is without modification
- Use for: Props that need special handling

**Adding Props:**
1. Select prop objects
2. Click **Add Prop** in Advanced Options
3. Object is marked as prop

**Removing Props:**
1. Select prop objects
2. Click **Remove Prop**

**Current Props:** Listed in the panel when present

### Copy Only Handling

**Controls:** Objects that are copied without baking

**When to use:**
- Objects with special shaders
- Transparent particles
- Effects that shouldn't be baked
- Objects needing separate materials

**Adding Copy Only:**
1. Select objects
2. Click **Add Copy Only**
3. Objects won't be baked

**Removing Copy Only:**
1. Select objects
2. Click **Remove Copy Only**

---

## Material Setup Options

### Phong Setup

**Controls:** Configures materials for Phong shading (Garry's Mod)

**When to enable:**
- ✅ Garry's Mod export
- ✅ Source Engine games
- ✅ Want specular highlights

**When to disable:**
- ❌ Unity/Unreal (use PBR instead)
- ❌ VRChat (use Standard shader)

**What it does:**
- Configures textures for Source Engine
- Sets up .VMT material files
- Enables phong shading
- Adds specular highlights

### Specular Setup

**Controls:** Uses Specular workflow instead of Metallic

**When to enable:**
- ✅ Older game engines expecting specular
- ✅ Non-PBR workflows
- ✅ Specific engine requirements

**When to disable:**
- ❌ Modern PBR engines (Unity, Unreal)
- ❌ VRChat (use metallic)

**Specular Alpha Pack:**
- None: Specular in RGB only
- Smoothness: Pack smoothness in alpha

**Specular Smoothness Overlay:**
- Multiplies smoothness over specular map
- Creates more realistic specular highlights

---

## Texture Packing Options

Tuxedo automatically packs multiple texture types into RGBA channels to save texture slots and VRAM.

### Diffuse Alpha Pack

**Controls:** What to pack into Diffuse texture's alpha channel

**Options:**

**NONE**
- Alpha channel unused
- Use when: Need transparency in diffuse alpha

**SMOOTHNESS**
- Packs smoothness map into diffuse alpha
- Saves one texture slot
- Common in PBR workflows
- Use when: Have smoothness but not transparency

**TRANSPARENCY**
- Packs transparency into diffuse alpha
- For see-through materials
- Use when: Model has transparent parts

**Auto-Detect:** Automatically chooses based on your materials

### Normal Alpha Pack

**Controls:** What to pack into Normal map's alpha channel

**Options:**

**NONE**
- Alpha channel unused

**HEIGHT**
- Packs height/displacement
- For parallax effects (advanced)

**DETAIL**
- Packs detail mask
- For detail mapping (advanced)

**SMOOTHNESS**
- Alternative location for smoothness
- Use when diffuse alpha is taken

### Metallic Alpha Pack

**Controls:** What to pack into Metallic map's alpha channel

**Options:**

**NONE**
- Alpha channel unused

**SMOOTHNESS**
- Packs smoothness (most common)
- Standard PBR setup in many engines

**AO**
- Packs ambient occlusion
- Saves a texture slot

**Auto-Detect:** Usually picks Smoothness

---

## Texture Modifications

### Diffuse Options

**Diffuse Vertex Colors:**
- Bakes diffuse into vertex colors instead of texture
- Saves VRAM, no texture needed
- Only works for simple/flat coloring
- Not suitable for detailed textures

**Diffuse Premultiply AO:**
- Multiplies AO into diffuse texture
- Quest optimization (saves shader operations)
- Creates `_questdiffuse.png` automatically
- Opacity: 0.0-1.0 (how much AO to blend)

**Diffuse Emit Overlay:**
- Adds emission on top of diffuse
- For glowing areas
- Use when: Want subtle glow effect

### Normal Options

**Invert Green Channel:**
- Flips Y-axis of normal map
- Some engines expect inverted normals
- Try enabling if normals look wrong in engine

**Preserve Custom Normals:**
- Maintains custom normal data from mesh
- Use when: Mesh has custom normal editing
- Disable if: Causes artifacts

### Smoothness Options

**Smoothness Premultiply AO:**
- Darkens smoothness with AO
- Makes crevices less shiny (realistic)
- Opacity: 0.0-1.0 (blending amount)

**Metallic Pack AO:**
- Puts AO in metallic's green channel
- Alternative packing method
- Use when: Need AO separate from diffuse

---

## Bone Conversion

### Translate Bone Names

**Controls:** Converts bone names to target platform naming

**When to enable:**
- ✅ Garry's Mod (converts to ValveBiped)
- ✅ Exporting to specific engine with naming requirements

**When to disable:**
- ❌ VRChat (uses standard humanoid names)
- ❌ Custom rigs that shouldn't be renamed

**What it does:**
- Renames bones to platform-specific names
- Ensures compatibility with target engine
- Maintains bone hierarchy

---

## Image Export Format

**Controls:** What format to save textures as

**Options:**

**PNG**
- Lossless compression
- Larger files
- Best quality
- Industry standard

**JPEG**
- Lossy compression
- Smaller files
- Good for diffuse
- Don't use for normals/data maps

**TGA**
- Uncompressed or RLE compressed
- Large files
- Maximum quality
- Some engines prefer this

**Recommendation:** PNG for almost everything

---

## Practical Examples

### Example 1: VRChat Quest Good

```
Animation Weighting: Enabled (0.5 factor, include shapekeys)
Merge Twist Bones: Enabled
Prop Bone Handling: BONE (for toggleable items)
Diffuse Alpha Pack: SMOOTHNESS
Metallic Alpha Pack: SMOOTHNESS
Diffuse Premultiply AO: Enabled (0.6 opacity)
Smoothness Premultiply AO: Enabled (0.4 opacity)
Normal Invert G: Disabled
Image Format: PNG
```

### Example 2: VRChat Desktop Excellent

```
Animation Weighting: Enabled (0.7 factor)
LODs: Disabled (VRChat doesn't use)
Merge Twist Bones: Disabled (keep realistic rotation)
Prop Bone Handling: BONE
Diffuse Alpha Pack: SMOOTHNESS
Metallic Alpha Pack: AO
Normal Alpha Pack: NONE
Diffuse Premultiply AO: Disabled
Image Format: PNG
```

### Example 3: Garry's Mod Player Model

```
Animation Weighting: Enabled (0.5 factor)
Physics Model: Enabled (use LOD 2)
Merge Twist Bones: Enabled
Phong Setup: Enabled
Translate Bone Names: Enabled (to ValveBiped)
Diffuse Alpha Pack: SMOOTHNESS
Normal Invert G: Disabled
Export Format: GMOD
Image Format: PNG
```

---

## Tips for Advanced Users

1. **Test incrementally** - Change one option at a time
2. **Use presets as starting point** - Auto-Detect sets good defaults
3. **Match engine expectations** - Check target platform docs
4. **Texture packing saves VRAM** - Let auto-detect optimize
5. **LODs only when needed** - Not all platforms support them
6. **Animation Weighting is powerful** - Essential for faces
7. **Bone conversion for compatibility** - Especially Gmod

---

**Related Pages:**
- [Platform Options](Platform-Options) - Basic platform settings
- [General Options](General-Options) - Global baking options
- [Bake Passes](Bake-Passes) - Understanding texture passes
- [Garry's Mod Export](Gmod-Export) - Gmod-specific details