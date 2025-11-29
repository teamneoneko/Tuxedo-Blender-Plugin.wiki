# Face Tracking

Face Tracking tools in Tuxedo allow you to automatically generate detailed facial tracking shapekeys for use with systems like Vive Facial Tracker, SRanipal, and VRChat's face tracking features.

## Overview

Instead of manually creating dozens of facial shapekeys, Tuxedo can intelligently generate them from just a few basic visemes (mouth shapes) that most models already have.

**What you need:**
- 3 basic visemes: AA, CH, OH
- 3 basic expressions: Blink, Smile, Frown

**What you get:**
- 60+ facial tracking shapekeys
- Compatible with SRanipal/Vive Facial Tracker
- Ready for VRChat face tracking

## Accessing Face Tracking

1. Open the **3D Viewport**
2. Press **N** to open the sidebar
3. Click the **Tuxedo** tab
4. Scroll to find the **FT Shapes** panel (below Tools panel)

## Requirements

### Mesh Selection

**First step:** Select which mesh contains facial shapekeys

**Mesh Selection Dropdown:**
- Lists all meshes in your scene
- Usually "Body" or "Face" mesh
- Must have existing shapekeys
- Select the mesh with your visemes

**If no shapekeys:**
- Panel will show: "Mesh has no shapekeys"
- Create basic visemes first
- See [Creating Basic Visemes](#creating-basic-visemes) below

### Required Visemes

Tuxedo needs these 6 basic shapekeys to generate facial tracking:

1. **AA (vrc.v_aa)** - Open mouth, jaw down
2. **CH (vrc.v_ch)** - Teeth together, lips apart
3. **OH (vrc.v_oh)** - Round mouth, lips forward
4. **Blink** - Eyes closed
5. **Smile** - Corners of mouth up
6. **Frown** - Corners of mouth down

**Don't have these?** See below for how to create them.

## Configuration

### Select Source Visemes

For each required shapekey, select it from the dropdown:

#### AA Viseme
**Dropdown:** Select your "AA" or "ah" shapekey
- Open mouth shape
- Jaw down
- Teeth visible
- Common names: vrc.v_aa, aa, ah, jaw_open

#### CH Viseme  
**Dropdown:** Select your "CH" shapekey
- Teeth together
- Lips pulled back/apart
- Slight smile shape
- Common names: vrc.v_ch, ch, e, teeth

#### OH Viseme
**Dropdown:** Select your "OH" shapekey
- Round mouth
- Lips forward (pursed)
- Small mouth opening
- Common names: vrc.v_oh, oh, o, oo

#### Blink
**Dropdown:** Select your blink shapekey
- Eyes fully closed
- Both eyes together (or use single eye blink)
- Common names: blink, blink_all, eye_close

#### Smile
**Dropdown:** Select your smile shapekey
- Mouth corners raised
- Happy expression
- Can be subtle or exaggerated
- Common names: smile, happy, joy

#### Frown
**Dropdown:** Select your frown shapekey
- Mouth corners lowered
- Sad expression
- Can be subtle or exaggerated
- Common names: frown, sad, sorrow

### Basis Shape

**What it is:** The default/neutral face shape

**Selection:** First option in all dropdowns (usually "Basis")

**Important:** Don't select Basis for the required shapekeys! Choose your actual viseme shapes.

## Generated Shapekeys

### SRanipal Shape List

Tuxedo generates shapekeys compatible with Vive SRanipal and facial tracking systems. Here are the categories:

#### Eye Shapes
Based on your **Blink** shapekey:
- `Eye_Left_Blink` - Left eye close
- `Eye_Right_Blink` - Right eye close
- `Eye_Left_Squeeze` - Tight left eye close
- `Eye_Right_Squeeze` - Tight right eye close
- `Eye_Left_Wide` - Left eye wide open
- `Eye_Right_Wide` - Right eye wide open
- `Eye_Left_Look_Up` - Left eye look up
- `Eye_Right_Look_Up` - Right eye look up
- `Eye_Left_Look_Down` - Left eye look down
- `Eye_Right_Look_Down` - Right eye look down
- `Eye_Left_Look_Left` - Left eye look left
- `Eye_Right_Look_Right` - Right eye look right

#### Jaw Shapes
Based on your **AA** viseme:
- `Jaw_Open` - Mouth open (from AA)
- `Jaw_Forward` - Jaw pushed forward
- `Jaw_Left` - Jaw shifted left
- `Jaw_Right` - Jaw shifted right

#### Mouth Shapes
Based on **CH** and **OH** visemes:
- `Mouth_Ape_Shape` - Primate mouth shape
- `Mouth_Upper_Up_Left` - Upper lip raised left
- `Mouth_Upper_Up_Right` - Upper lip raised right
- `Mouth_Lower_Down_Left` - Lower lip lowered left
- `Mouth_Lower_Down_Right` - Lower lip lowered right
- `Mouth_Upper_Overturn` - Upper lip curl
- `Mouth_Lower_Overturn` - Lower lip curl
- `Mouth_Pout` - Lips pushed forward
- `Mouth_Smile_Left` - Smile on left
- `Mouth_Smile_Right` - Smile on right
- `Mouth_Sad_Left` - Frown on left
- `Mouth_Sad_Right` - Frown on right

#### Cheek Shapes
Based on **Smile**:
- `Cheek_Puff_Left` - Left cheek puffed
- `Cheek_Puff_Right` - Right cheek puffed
- `Cheek_Suck` - Cheeks sucked in

...and many more (60+ total shapes)

### Auto-Population

**Smart Detection:** Tuxedo automatically populates shapes when possible

**How it works:**
1. Analyzes your selected visemes
2. Looks for keywords in shapekey names
3. Auto-fills matching shapes
4. You can override any auto-filled shape

**Auto-fill examples:**
- Blink shapes auto-fill from your Blink
- Jaw shapes auto-fill from your AA
- Smile/Sad shapes from your Smile/Frown

**Disabled shapes:**
- If a shape is auto-populated, the field is disabled
- Shows you what will be generated
- Prevent conflicts with your source visemes

## Using Face Tracking

### Step-by-Step Guide

**1. Prepare your model:**
- Ensure you have the 6 required basic shapekeys
- Name them clearly (helps with auto-detection)

**2. Open Face Tracking panel:**
- Select mesh from dropdown
- Panel shows shapekey selection interface

**3. Select source visemes:**
- Choose AA viseme from dropdown
- Choose CH viseme from dropdown
- Choose OH viseme from dropdown
- Choose Blink from dropdown
- Choose Smile from dropdown
- Choose Frown from dropdown

**4. Review auto-population:**
- Check which shapes auto-filled
- Verify selections are correct
- Override any incorrect auto-fills

**5. Customize if needed:**
- Enable/disable specific shapes (checkboxes)
- Choose alternate source shapes
- Basis = don't generate that shape

**6. Generate shapes:**
- Click **Create Face Tracking Shapes** button
- Wait for processing (may take a moment)
- 60+ new shapekeys are created!

**7. Test results:**
- Open Shapekey panel
- Test each new shapekey
- Adjust values to see movements
- Verify quality

### Enable/Disable Individual Shapes

**Checkboxes:** Each shape has an enable/disable checkbox

**Purpose:** Control which shapes are generated

**When to disable:**
- Don't need specific shapes
- Shape conflicts with existing
- Want to create that shape manually later
- Reduce total shapekey count

**Default:** All enabled

**Recommendation:** Generate all first, delete unwanted ones later

## Creating Basic Visemes

If you don't have the required visemes, you need to create them first.

### Using Blender Shapekeys

**Steps:**

1. **Select your face mesh**
2. **Go to Object Data Properties** (green triangle icon)
3. **Add Basis shape:**
   - Click "+" next to Shape Keys
   - First key is automatically "Basis"
4. **Add AA viseme:**
   - Click "+" again
   - Rename to "vrc.v_aa"
   - Edit Mode: Move vertices for open mouth
   - Object Mode: Check shape at value 1.0
5. **Repeat for other visemes:**
   - CH: Teeth together, lips apart
   - OH: Round mouth, lips forward
   - Blink: Eyes closed
   - Smile: Mouth corners up
   - Frown: Mouth corners down

### Using Cats Blender Plugin

**If you have Cats installed:**

1. Use Cats' **Viseme** panel
2. Click "Create Visemes" button
3. Cats generates basic VRChat visemes
4. Already named correctly
5. Ready to use with Tuxedo Face Tracking!

**Recommended workflow:**
- Use Cats to import and create basic visemes
- Use Tuxedo Face Tracking to generate advanced shapes
- Perfect combination!

### Importing from Other Models

**If source model has shapekeys:**

1. **Shape Key Transfer:**
   - Use Blender's Data Transfer modifier
   - Or manually copy shapekeys
   - Match vertex order important

2. **From MMD models:**
   - Usually have visemes already
   - May need renaming
   - Common shapes: あ (AA), い (CH), う (OH)

## VRChat Integration

### Using Generated Shapes in VRChat

**Avatar Descriptor Setup:**

1. **Export model** with Face Tracking shapes
2. **Import to Unity**
3. **VRChat SDK Avatar Descriptor:**
   - Look for Face Tracking section (Quest and PC)
   - Enable Face Tracking
4. **Unity automatically detects** standard shape names
5. **Test in VRChat:**
   - Enable face tracking in settings
   - Use supported hardware (Vive Facial Tracker, iPhone ARKit, etc.)

### Supported Hardware

**VRChat Face Tracking works with:**
- Vive Facial Tracker
- Valve Index (eye tracking)
- iPhone/iPad with ARKit (via app)
- Vive Pro Eye
- Other SRanipal-compatible devices

**Setup in VRChat:**
- Settings > Avatar > Face Tracking
- Enable "Allow Face Tracking"
- Calibrate as needed

## Tips & Best Practices

### Creating Quality Source Visemes:

**AA (Open Mouth):**
- Jaw should drop significantly
- Tongue may lower
- Inside of mouth visible
- Natural "ah" sound shape

**CH (Teeth):**
- Teeth visible
- Lips pulled back
- Slight smile
- "Ch" or "E" sound

**OH (Round):**
- Lips forward
- Small opening
- Circular shape
- "O" or "oo" sound

**Blink:**
- Smooth eyelid close
- Both eyes together
- Natural blink curve
- Can have partial blinks (0.0-1.0)

**Smile:**
- Corners up
- Natural happy expression
- Can be subtle
- Eyes may squint slightly

**Frown:**
- Corners down
- Natural sad expression
- Can be subtle
- Chin may raise slightly

### Optimization:

1. **Start with good basics** - Quality input = quality output
2. **Test source shapes first** - Make sure they look good
3. **Generate all shapes** - Can delete unwanted ones later
4. **Review results** - Some shapes may need manual adjustment
5. **Test in target platform** - VRChat, game engine, etc.

### Common Issues:

**Generated shapes look wrong:**
- Check source visemes are good quality
- Verify correct shapes were selected
- Source shapes may need more extreme movement

**Too many shapekeys:**
- Some platforms have limits
- Disable unneeded shapes before generating
- Or delete unnecessary shapes after

**Shapes don't work in VRChat:**
- Check naming matches SRanipal standards
- Enable face tracking in Avatar Descriptor
- Test with supported hardware

**Asymmetric results:**
- Source visemes may be asymmetric
- Create separate left/right versions
- Or fix source shapes first

## Advanced Usage

### Custom Shape Mixing

**Combine multiple sources:**
- Use different visemes for different shape groups
- Mix and match for best results
- Example: AA for jaw, CH for lips separately

### Manual Refinement

**After generation:**
1. Review all generated shapes
2. Open Shape Key editor
3. Adjust shapes that need refinement
4. Use sculpting to perfect shapes
5. Test with face tracking hardware

### Shape Key Drivers

**Advanced users:**
- Add drivers to generated shapes
- Create compound movements
- Link related shapes
- Automate expressions

## Troubleshooting

**Panel shows "Mesh has no shapekeys":**
- Selected mesh doesn't have shapekeys
- Create basic visemes first
- Or select different mesh

**"Select shapes first" message:**
- You must select all 6 required shapes
- Can't skip any
- Use Basis to skip specific generated shapes

**Generation fails:**
- Check Blender console for errors
- Verify mesh topology is good
- Source shapes may be invalid
- Try one source shape at a time

**Results are distorted:**
- Source shapes may be too extreme
- Or not extreme enough
- Mesh may have modifiers interfering
- Apply modifiers before generating

## Workflow Example

**Complete workflow:**

1. **Import model** (with or without visemes)
2. **If no visemes:** Create basic 6 shapes manually or with Cats
3. **Open Face Tracking panel**
4. **Select face mesh**
5. **Select source shapes** (AA, CH, OH, Blink, Smile, Frown)
6. **Review auto-population**
7. **Click Create Face Tracking Shapes**
8. **Test generated shapes** in Blender
9. **Use Tuxedo Bake** to optimize model
10. **Export to Unity/VRChat**
11. **Set up Avatar Descriptor** with face tracking
12. **Test in VRChat** with tracking hardware

---

**Related Pages:**
- [Tools Panel](Tools) - Other utility tools
- [Quick Start Guide](Quick-Start) - Getting started with Tuxedo
- [Baking Overview](Baking) - Complete baking workflow

**External Resources:**
- [VRChat Face Tracking Documentation](https://docs.vrcft.io/docs/intro/getting-started)
- [Vive SDK](https://developer.vive.com/eu/support/sdk/category_howto/where-to-download-eye-tracking-runtime-and-sdk.html)
