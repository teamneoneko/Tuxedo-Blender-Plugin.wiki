# Bake Passes

Bake passes determine what textures will be generated during the baking process. Each pass creates a specific type of texture map that controls different visual aspects of your model.

## Understanding PBR Workflow

Tuxedo uses a **Physically Based Rendering (PBR)** workflow, which means it bakes textures that work with modern game engines' lighting systems. Each pass contributes to the final appearance of your model.

## Accessing Bake Passes

In the **Tuxedo Bake** panel:
1. Look for the section tabs at the top
2. Click the **PASSES** tab (texture icon)
3. Here you can enable/disable individual passes

> **Tip:** Use the Auto-Detect buttons to automatically select appropriate passes for your model!

## Available Bake Passes

### Diffuse (Color)

**What it does:** Bakes the base color of your model without any lighting information.

**When to use:** Almost always! This is the fundamental texture that gives your model its colors and patterns.

**Options:**
- **Bake Projected Diffuse Light** - Includes reflected light from the environment, creating a "pre-lit" look
  - **Opacity** - Controls how much the projected light affects the result (0.0 = none, 1.0 = full)

**Alpha Channel Packing:**
- **None** - Alpha channel is left empty
- **Smoothness** - Packs smoothness map into alpha (saves a texture slot)
- **Transparency** - Packs transparency into alpha (for transparent materials)

**Visual Example:**
- With Diffuse: Model shows colors and patterns
- Without Diffuse: Model is flat gray

> **Quest Note:** When using Ambient Occlusion, a separate `*_questdiffuse.png` is generated with AO pre-multiplied for better Quest performance.

---

### Normal (Bump Map)

**What it does:** Stores information about surface direction, making flat surfaces appear to have depth and detail.

**When to use:** Highly recommended, especially when decimating! This is what allows Tuxedo to bake high-poly detail onto low-poly models.

**How it works:** Normal maps shade surfaces as if they're facing different directions, creating the illusion of geometric detail without additional polygons.

**Options:**
- **Invert Green Channel** - Flips the Y-axis of normals (needed for some game engines)
- **Preserve Custom Normals** - Maintains any custom normal data from the original mesh

**Visual Example:**
- With Normal: Model shows surface detail, wrinkles, seams
- Without Normal: Model looks smooth and plastic-like

**Technical Note:** Tuxedo first bakes normals in Object space from the high-poly model, decimates, then rebakes to Tangent space. This preserves detail extremely well.

---

### Smoothness (Roughness)

**What it does:** Controls how shiny or matte different parts of your model appear.

**When to use:** If your model has materials with varying shininess (skin, metal, fabric, plastic, etc.)

**How it works:** Created by inverting the 'Roughness' value from Blender's Principled BSDF. White = very smooth/shiny, Black = very rough/matte.

**Visual Example:**
- With Smoothness: Metal parts are shiny, fabric is matte
- Without Smoothness: Everything has uniform shininess

**Common uses:**
- Shiny eyes and glossy lips
- Metallic jewelry and accessories
- Leather and plastic materials
- Wet-looking surfaces

---

### Ambient Occlusion (AO)

**What it does:** Adds shadows in crevices and areas where light would naturally be blocked, creating depth and realism.

**When to use:** Highly recommended for adding detail! However, be careful with animated parts (see below).

**Options:**
- **Set eyes to full brightness** - Prevents dark eye sockets from projecting onto eye surfaces (highly recommended)

**Important Notes:**
- ⚠️ AO is baked in the model's current pose, so animated areas may show incorrect shadows
- Eyes, mouths, and other moving parts should usually be excluded
- Can cause artifacts if clothing deforms significantly during animation
- Not detected by Auto-Detect (you must enable manually)

**Visual Example:**
- With AO: Model has depth, shadowed corners, realistic contact shadows
- Without AO: Model looks flat and lacks depth

**Quest Optimization:** When AO is enabled, Tuxedo creates:
- `*_questdiffuse.png` - Diffuse with AO pre-multiplied (saves shader operations)
- This is more performant than using separate AO maps on Quest

**Multires Warning:** If using Multires modifiers with **Set eyes to full brightness**, you may get errors. Consider using ambient occlusion shapekeys instead.

---

### Transparency (Alpha)

**What it does:** Creates transparency information for see-through materials.

**When to use:** If your model has transparent parts (glass, thin fabrics, hair cards).

**How it works:** Baked from the Alpha output of your materials. Not a native Blender bake pass, so may be prone to some issues.

**Visual Example:**
- With Transparency: Hair cards are see-through, glass is transparent
- Without Transparency: All materials are fully opaque

---

### Metallic

**What it does:** Defines which parts of your model are metallic vs non-metallic.

**When to use:** If your model has actual metal parts (jewelry, armor, mechanical parts).

**How it works:** Binary-ish property where 0 = non-metal (diffuse reflection) and 1 = metal (colored reflection). Affects how light reflects off surfaces.

**Options:**
- **Alpha Channel Packing** - What to pack in the alpha channel:
  - **None** - Alpha channel unused
  - **Smoothness** - Packs smoothness map (common PBR setup)
  - **Ambient Occlusion** - Packs AO into metallic's alpha

**Visual Example:**
- With Metallic: Metal reflects environment, non-metal reflects white light
- Without Metallic: Everything reflects like a dielectric (non-metal)

**Common uses:**
- Gold/silver jewelry
- Metal armor pieces
- Weapon parts
- Zippers and buttons

---

### Emission

**What it does:** Bakes glowing/light-emitting parts of your model.

**When to use:** For anything that should glow (screens, LEDs, magical effects, eyes).

**Options:**
- **Bake Projected Light** - Performs a full render instead of just copying emission values
  - Creates a "fake realtime lighting" effect
  - Lights project onto neighboring surfaces
  - Quest-compatible!
  - Much slower to bake
- **Exclude Eyes** - Prevents eye emission from projecting everywhere (recommended with Projected Light)
- **Opacity** - Controls projected emission intensity

**Visual Example:**
- With Emission: Screens glow, magical runes shine
- Without Emission: Glowing parts are just their base color

**Important:** In Unity, you MUST:
1. Enable **Emission** checkbox in the material
2. Set **Emission Color** to white (#FFFFFF)
3. Otherwise the emission texture won't show

---

### Displacement (Height)

**What it does:** Creates height maps that can be used for true parallax displacement or detail.

**When to use:** Advanced users only. Requires special setup and shader support.

**How it works:** Stores height information that can create real stereo depth in VR or be used for advanced displacement techniques.

**Setup Requirements:**
- Usually requires a **Detail** UV map
- Needs displacement-capable shaders
- Tutorial TBD!

---

### Detail

**What it does:** Advanced feature for baking detail masks when using a detail UV map.

**When to use:** Expert users who want astonishing detail levels with minimal VRAM overhead.

**Requirements:**
- Model must have a UV map named **"Detail Map"**
- Manual configuration required
- Tutorial coming soon!

---

## Recommended Pass Combinations

### Minimal (Quest - Good Performance)
- ✅ Diffuse
- ✅ Ambient Occlusion (pre-multiplied in questdiffuse)
- Result: 1 texture, ~2-3MB

### Standard (Quest)
- ✅ Diffuse
- ✅ Normal
- ✅ Ambient Occlusion
- Result: 2-3 textures, ~5-8MB

### Full PBR (Desktop)
- ✅ Diffuse
- ✅ Normal
- ✅ Smoothness
- ✅ Metallic
- ✅ Ambient Occlusion
- ✅ Emission (if needed)
- Result: 4-5 textures, ~10-20MB

### Maximum Quality (Desktop)
- ✅ All of the above
- ✅ Projected Diffuse Light
- ✅ Projected Emission
- Result: Maximum visual fidelity, slower bake

## Pass Packing & Optimization

Tuxedo automatically optimizes texture packing based on which passes you enable:

### Common Packing Strategies:

**Diffuse RGBA:**
- R,G,B: Diffuse color
- A: Smoothness or Transparency

**Metallic RGBA:**
- R: Metallic
- G: (unused)
- B: (unused)
- A: Smoothness or Ambient Occlusion

**Normal RGBA:**
- R,G,B: Normal map X,Y,Z
- A: Detail mask or Height

This packing allows 4-5 texture "types" to be stored in just 2-3 actual textures, saving VRAM!

## Auto-Detect Feature

The Auto-Detect buttons scan your materials and automatically enable passes:

**Detects:**
- ✅ Diffuse (if color textures present)
- ✅ Normal (if normal maps or bump present)
- ✅ Smoothness (if roughness varies)
- ✅ Metallic (if metallic values > 0)
- ✅ Emission (if emission strength > 0)
- ✅ Transparency (if alpha is used)

**Does NOT Detect:**
- ❌ Ambient Occlusion (too situational - enable manually)
- ❌ Projected lighting (advanced feature)
- ❌ Displacement/Detail (advanced features)

## Performance Impact

### Bake Time:
- Fastest: Diffuse, Metallic, Smoothness, Transparency
- Medium: Normal, Emission
- Slowest: Ambient Occlusion, Projected Light

### Runtime Performance:
- Quest-friendly: Diffuse, Normal, packed alpha channels
- Desktop-friendly: All passes
- GPU-intensive: Many texture samples, unpacked textures

## Tips for Best Results

1. **Always use Normal maps when decimating** - This is Tuxedo's superpower
2. **Enable AO for stationary models** - Adds incredible depth
3. **Avoid AO on highly animated parts** - Can cause shadow artifacts
4. **Use Projected Light sparingly** - Looks amazing but bakes slowly
5. **Pack alpha channels** - Auto-Detect sets this up optimally
6. **Test on target platform** - What looks good on Desktop may not work on Quest

---

**Next:** Learn about [General Options](General-Options) to control resolution, UV generation, and more.