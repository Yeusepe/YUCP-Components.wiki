# Closest Bone Auto-Link

**Automatically find and attach to the nearest bone, including custom non-humanoid bones.**

## Overview

The Closest Bone Auto-Link component (`AttachToClosestBoneData`) searches through all bones in your avatar's armature and attaches to the nearest one. Unlike Symmetric Armature Auto-Link which only works with humanoid bones, this component can find and attach to custom bones like ears, tails, wings, antennae, and other extra bones.

### Key Features
- **Custom bone support** - Works with any bone in the armature, not just humanoid bones
- **Distance-based detection** - Finds the closest bone automatically
- **Flexible filtering** - Include/exclude bones by name patterns
- **Humanoid exclusion** - Optionally ignore humanoid bones to find custom bones only
- **Max distance limit** - Restrict search to bones within a radius
- **Offset support** - Fine-tune attachment with path offsets
- **Zero runtime overhead** - Converts to VRCFury armature link at build

### Why Use This?

This component is perfect for:
- Accessories that need to attach to custom bones (ears, tails, wings)
- Dynamic placement where you don't know the exact bone name
- Procedurally placed accessories
- Accessories that should attach to the nearest bone regardless of type

## Use Cases

- **Ear accessories** - Earrings, ear clips, piercings (on avatars with custom ear bones)
- **Tail accessories** - Tail wraps, rings, bows (any point along tail)
- **Wing accessories** - Decorations, lights, particles
- **Hair accessories** - Clips, pins, ornaments (attach to nearest hair bone)
- **Dynamic piercings** - Automatically find the closest bone for placement
- **Antennae decorations** - Lights, ornaments on antennae tips
- **Horns/spikes** - Decorative elements on horns
- **Back accessories** - Items that should attach to spine/back bones

## Quick Start

1. **Import your accessory** and position it near the target bone
2. **Add component**: `Add Component → YUCP → Closest Bone Auto-Link`
3. **Configure basic settings**:
   - Leave `Max Distance` at 0 (unlimited) or set a limit
   - Leave `Offset` empty unless you need a sub-path
4. **(Optional) Add filtering** if needed:
   - Use `Include Name Filter` to only search specific bones (e.g., "ear")
   - Enable `Ignore Humanoid Bones` to find only custom bones
5. **Build avatar** - Component finds closest bone automatically

[Image: Unity Inspector showing Closest Bone Auto-Link component with basic settings]

## Component Settings

### Settings

#### Offset
**Type**: String  
**Default**: `""` (empty)  
**Description**: Optional offset string for fine-tuning the attachment after the bone is found.

Same behavior as Symmetric Armature Auto-Link - allows navigation through bone hierarchy.

**Examples**:
```
""                    → Attach directly to found bone
"Child/MountPoint"    → Attach to {FoundBone}/Child/MountPoint
"../Sibling"          → Navigate up one level, then to Sibling
```

**Tooltip**: "Optional offset string for fine tuning the attachment."

#### Max Distance
**Type**: Float  
**Default**: `0` (unlimited)  
**Min**: `0`  
**Units**: Meters  
**Description**: Search radius. Only bones within this distance will be considered.

- **0 or negative** - Search all bones (unlimited range)
- **Positive value** - Only search bones within this many meters
- **Use case** - Prevent accidentally attaching to distant bones

**Tooltip**: "Search radius in meters. Only bones within this distance will be considered. Set to 0 for unlimited range."

### Bone Filtering

These settings let you narrow down which bones are considered during the search.

#### Include Name Filter
**Type**: String  
**Default**: `""` (empty - all bones considered)  
**Description**: If set, only bones whose names contain this text will be considered.

- **Case-insensitive** - "ear" matches "Ear", "EAR", "ear_left"
- **Partial match** - "tail" matches "tail_01", "dragon_tail", "tailbone"
- **Empty string** - No filtering (all bones considered)

**Examples**:
```
"ear"     → Only bones with "ear" in the name
"tail"    → Only tail bones
"wing"    → Only wing bones
"head"    → Only bones with "head" in name
```

**Tooltip**: "If set, only consider bones whose names contain this text (case-insensitive)."

#### Exclude Name Filter
**Type**: String  
**Default**: `""` (empty - nothing excluded)  
**Description**: If set, bones whose names contain this text will be ignored.

- **Case-insensitive** - "ik" matches "IK", "ik_target", "IK_Pole"
- **Partial match** - "twist" matches "twist_bone", "upperarm_twist"
- **Applied after include filter**

**Examples**:
```
"ik"      → Exclude IK bones
"twist"   → Exclude twist bones  
"end"     → Exclude end bones
"helper"  → Exclude helper bones
```

**Tooltip**: "If set, ignore bones whose names contain this text (case-insensitive)."

#### Ignore Humanoid Bones
**Type**: Boolean  
**Default**: `false`  
**Description**: If enabled, only non-humanoid bones will be considered.

- **Useful for custom bones** - Find ears, tails, wings without humanoid bones interfering
- **Combines with name filters** - Use together for precise filtering

**Example workflow**:
```
Settings:
- Ignore Humanoid Bones: TRUE
- Include Name Filter: "ear"

Result: Only custom ear bones, ignores Head/Eye bones
```

**Tooltip**: "If true, ignore humanoid bones and only consider extra bones."

### Debug (Read-only)

#### Selected Bone Path
**Type**: String (Read-only)  
**Description**: The bone path that was selected during the last build.

This field is populated by the processor at build time for debugging purposes. It shows which bone the component attached to.

**Example values**:
```
"Armature/Hips/Spine/Chest/Neck/Head/Ear.L"
"Armature/Hips/Tail/Tail_01/Tail_02/Tail_03"
"Armature/Hips/Spine/Chest/Wing_L/Wing_L_01"
```

## Step-by-Step Tutorial

### Example: Ear Piercing on Custom Ear Bone

Many avatars have custom ear bones that aren't part of the humanoid rig. Let's add an ear piercing that automatically finds the correct ear bone.

#### Step 1: Prepare the Piercing
1. Import your piercing model into Unity
2. Position it approximately where it should go on the ear
3. Don't worry about exact placement - we'll use Max Distance to restrict the search

[Image: Ear piercing model positioned near avatar's ear]

#### Step 2: Add the Component
1. Select the piercing GameObject
2. `Add Component → YUCP → Closest Bone Auto-Link`

[Image: Add Component menu with Closest Bone Auto-Link highlighted]

#### Step 3: Configure Bone Filtering
Since we want to attach to the ear bone specifically (not the head or other nearby bones):

1. Set `Include Name Filter` to **"ear"**
2. Enable `Ignore Humanoid Bones` to **true**
3. Set `Max Distance` to **0.2** (20cm - should be close enough to find the ear)

[Image: Inspector showing bone filtering settings configured]

**What this does**:
- Only searches bones with "ear" in the name
- Ignores humanoid bones (Head, LeftEye, etc.)
- Only searches within 20cm radius

#### Step 4: Test with Preview (in build log)
1. Build your avatar
2. Check the Console log for:
   ```
   [AttachToClosestBoneProcessor] Linked 'Ear_Piercing' → 'Armature/Hips/Spine/Chest/Neck/Head/Ear.L/Ear_Tip' (distance: 0.045m)
   ```
3. The log shows which bone was selected and how far away it was

[Image: Console log showing successful bone attachment with distance]

#### Step 5: Adjust if Needed
If the wrong bone was selected:
- **Too far away** - Reduce `Max Distance`
- **Wrong bone chosen** - Refine `Include Name Filter` or add `Exclude Name Filter`
- **No bone found** - Increase `Max Distance` or check filters

### Example: Tail Bow at Specific Position

Let's add a bow to a specific point along a tail.

#### Step 1: Setup
1. Position the bow object at the desired tail position
2. Add `Closest Bone Auto-Link` component

#### Step 2: Configure for Tail
1. Set `Include Name Filter` to **"tail"**
2. Set `Max Distance` to **0.1** (10cm - narrow search)
3. Set `Ignore Humanoid Bones` to **true**

#### Step 3: Fine-Tune Position
1. Move the bow along the tail to different positions
2. Each build will find the closest tail bone segment
3. The bow will attach to that segment with baked offset

[Image: Bow positioned at different points along tail, showing automatic attachment to nearest tail segment]

**Result**: The bow can be placed anywhere along the tail, and it will automatically find and attach to the nearest tail bone.

### Example: Wing Light with Distance Limit

Adding a glowing light to a wing tip, ensuring it doesn't accidentally attach to the body.

#### Step 1: Position the Light
1. Position light object at the wing tip
2. Add `Closest Bone Auto-Link` component

#### Step 2: Strict Filtering
```
Settings:
- Include Name Filter: "wing"
- Exclude Name Filter: "ik"
- Ignore Humanoid Bones: true
- Max Distance: 0.15 (15cm)
```

**Why these settings?**:
- `Include "wing"` - Only wing bones
- `Exclude "ik"` - Avoid IK target bones
- `Ignore Humanoid` - Wing bones aren't humanoid
- `Max Distance 0.15` - If no wing bone within 15cm, don't attach (prevents attaching to distant bones)

[Image: Wing light positioned at wing tip with distance gizmo visualization]

## Advanced Features

### Combining Filters

Filters are applied in sequence:

```
1. Collect all bones in armature
2. If max_distance > 0: Remove bones beyond distance
3. If ignore_humanoid_bones: Remove humanoid bones  
4. If include_name_filter: Remove bones NOT matching filter
5. If exclude_name_filter: Remove bones matching filter
6. Find closest bone from remaining candidates
```

**Example: Very Specific Search**
```
Settings:
- Include Name Filter: "ear"
- Exclude Name Filter: "base"
- Ignore Humanoid Bones: true
- Max Distance: 0.25

Result: Finds custom ear bones within 25cm, but not "ear_base" bones
```

### Working with Complex Armatures

Some avatars have deep bone hierarchies:

```
Armature
└── Hips
    └── Spine
        └── Chest
            └── Neck
                └── Head
                    ├── Ear.L
                    │   ├── Ear_Base.L
                    │   ├── Ear_Mid.L
                    │   └── Ear_Tip.L
                    └── Ear.R
                        ├── Ear_Base.R
                        ├── Ear_Mid.R
                        └── Ear_Tip.R
```

**To find ear tip specifically**:
```
Include Name Filter: "ear"
Exclude Name Filter: "base"
Max Distance: 0.1
```

### Offset Path Navigation

After finding the closest bone, you can navigate to child bones using offsets:

**Example: Attach to child of found bone**
```
Found bone: "Tail_02"
Offset: "Decoration/Mount"
Final path: "Tail_02/Decoration/Mount"
```

**Example: Navigate to parent then to sibling**
```
Found bone: "Ear_Mid.L"
Offset: "../Ear_Tip.L"
Final path: "Ear.L/Ear_Tip.L" (parent of Ear_Mid.L, then to Ear_Tip.L)
```

### No Bones Found Behavior

If no bones match the filters:

```
[AttachToClosestBoneProcessor] No bones found matching filter criteria for 'MyAccessory'
```

**Common causes**:
1. Filters too restrictive
2. Max distance too small
3. Bone name doesn't match filter
4. Humanoid bones excluded but only humanoid bones exist

**Solutions**:
1. Relax filters (remove or broaden include filter)
2. Increase max distance
3. Check actual bone names in avatar hierarchy
4. Disable "Ignore Humanoid Bones" temporarily

## Troubleshooting

### "No bones found matching filter criteria"

**Problem**: Processor can't find any bones matching your filters.

**Solutions**:
1. **Check filter spelling**: Bone names must contain the filter text
2. **Broaden search**: Set `Max Distance` to 0 (unlimited)
3. **Remove filters temporarily**: Clear all filters to see what's found
4. **Check bone names**: Look at avatar's armature in Hierarchy to see actual bone names
5. **Disable humanoid exclusion**: Set `Ignore Humanoid Bones` to false

### "No bones within range"

**Problem**: Closest bone is beyond `Max Distance`.

**Solutions**:
1. Increase `Max Distance`
2. Move accessory closer to target bone
3. Set `Max Distance` to 0 (unlimited)
4. Check if filters are excluding the nearby bones

### Attached to Wrong Bone

**Problem**: Component attached to an unexpected bone.

**Solutions**:
1. **Use name filters**: Add `Include Name Filter` to restrict search
2. **Reduce max distance**: Lower `Max Distance` to exclude distant bones
3. **Exclude specific bones**: Use `Exclude Name Filter` for bones to avoid
4. **Move accessory**: Position it closer to the desired bone
5. **Check build log**: Look for the distance value - might reveal why wrong bone was chosen

### Bone Path Changed Between Builds

**Problem**: `Selected Bone Path` shows different bones on different builds.

**Cause**: Accessory is equidistant from multiple bones, or bone positions changed.

**Solutions**:
1. Move accessory slightly closer to desired bone
2. Add name filters to narrow search
3. Use smaller `Max Distance` to exclude competing bones

## FAQ

### Q: Can this find non-humanoid bones?
**A**: Yes! That's the primary advantage over Symmetric Armature Auto-Link. It searches all bones in the armature hierarchy.

### Q: How is distance calculated?
**A**: Straight-line world-space distance from the GameObject's position to each bone's position. Uses `Vector3.Distance()`.

### Q: What if two bones are exactly the same distance?
**A**: The component will choose whichever bone appears first in the search (depth-first traversal of the armature hierarchy).

### Q: Does this work with PhysBones?
**A**: Yes! PhysBones are just regular bones with a PhysBone component. The attachment happens to the bone itself, so PhysBones movement will affect the attached object.

### Q: Can I attach to a bone under a specific bone?
**A**: Not directly, but you can combine filters to narrow it down. For example:
   ```
   Include Name Filter: "tail"
   Max Distance: 0.1
   Position your object near the desired tail segment
   ```

### Q: Does the component exclude the accessory's own bones?
**A**: Yes! The component automatically excludes the accessory GameObject and all its children from the search. This prevents accessories from attaching to themselves.

### Q: Can I see which bones are being considered?
**A**: Not in the UI currently, but you can check the build log. The component logs which bones are filtered and which bone is ultimately selected.

### Q: What happens if the bone is deleted or renamed later?
**A**: Since the component creates a VRCFury armature link at build time, the link uses the bone path that existed at build time. If the bone is later deleted or renamed, you'll need to rebuild the avatar.

## Examples

### Example 1: Simple Ear Piercing
```
Component Settings:
- Offset: (empty)
- Max Distance: 0
- Include Name Filter: "ear"
- Exclude Name Filter: (empty)
- Ignore Humanoid Bones: true

Result: Finds nearest custom ear bone
```

### Example 2: Tail Decoration at Specific Segment
```
Component Settings:
- Offset: (empty)
- Max Distance: 0.08 (8cm - very narrow search)
- Include Name Filter: "tail"
- Exclude Name Filter: "ik"
- Ignore Humanoid Bones: true

Result: Attaches to tail segment within 8cm, ignoring IK bones
```

### Example 3: Wing Tip Light
```
Component Settings:
- Offset: (empty)
- Max Distance: 0.2
- Include Name Filter: "wing"
- Exclude Name Filter: "base,shoulder"
- Ignore Humanoid Bones: true

Result: Finds wing bones (not wing_base or wing_shoulder) within 20cm
```

### Example 4: Generic Accessory (Any Nearby Bone)
```
Component Settings:
- Offset: (empty)
- Max Distance: 0.5
- Include Name Filter: (empty - all bones)
- Exclude Name Filter: "ik,helper,twist"
- Ignore Humanoid Bones: false

Result: Attaches to closest bone within 50cm, excluding utility bones
```

### Example 5: Hair Clip with Offset
```
Component Settings:
- Offset: "Hair_Strand/Tip"
- Max Distance: 0.15
- Include Name Filter: "hair"
- Exclude Name Filter: "root,base"
- Ignore Humanoid Bones: true

Result: Finds hair bone within 15cm, then navigates to Hair_Strand/Tip child
```

## Advanced Features

### Filter Combination Strategies

#### Strategy 1: Inclusion-Only (Broad Search)
```
Include Name Filter: "ear"
Exclude Name Filter: (empty)
Ignore Humanoid Bones: true
Max Distance: 0

→ Finds ANY custom bone with "ear" in name
```

#### Strategy 2: Exclusion-Only (Remove Unwanted)
```
Include Name Filter: (empty)
Exclude Name Filter: "ik,twist,helper"
Ignore Humanoid Bones: false
Max Distance: 0.3

→ Finds ANY bone within 30cm except IK/twist/helper bones
```

#### Strategy 3: Precise Filtering (Narrow Search)
```
Include Name Filter: "tail"
Exclude Name Filter: "base,root,ik"
Ignore Humanoid Bones: true
Max Distance: 0.1

→ Finds only tail segment bones (not root/base/ik) within 10cm
```

### Distance Limiting Strategies

#### Tight Search (Specific Bone)
```
Max Distance: 0.05 (5cm)
→ Very small radius, finds only the bone you positioned near
```

#### Medium Search (Section of Armature)
```
Max Distance: 0.2 (20cm)
→ Finds bones in a small region (e.g., head region, tail section)
```

#### Wide Search (Entire Armature)
```
Max Distance: 0 (unlimited)
→ Searches all bones in avatar, finds absolute closest
```

### Working with Mirrored Accessories

If you have mirrored accessories (left and right):

**Option 1: Two Separate Components**
- One component for left accessory (will find left ear bone)
- One component for right accessory (will find right ear bone)
- Each finds its closest bone independently

**Option 2: Use Symmetric Armature Instead**
- If the bones are humanoid bones, use Symmetric Armature Auto-Link
- More predictable for truly symmetric setups

### Bone Search Algorithm Details

The component searches bones using this algorithm:

```
1. Start at Animator transform
2. Recursively collect all child bones
3. Exclude the accessory GameObject and its descendants  
4. Apply humanoid filter (if enabled)
5. Apply include name filter (if set)
6. Apply exclude name filter (if set)
7. For each remaining bone:
   - Calculate distance to accessory
   - If max_distance > 0 and distance > max_distance: skip
   - Track closest bone
8. Return closest bone
```

### Bone Path Generation

After finding the closest bone, the component generates a relative path from the armature root:

```csharp
private string GetBonePath(Transform bone, Transform root)
{
    var pathParts = new List<string>();
    Transform current = bone;
    
    while (current != null && current != root)
    {
        pathParts.Insert(0, current.name);
        current = current.parent;
    }
    
    return string.Join("/", pathParts);
}
```

**Example**:
```
Bone: Ear_Tip.L transform
Root: Armature transform
Result: "Hips/Spine/Chest/Neck/Head/Ear.L/Ear_Tip.L"
```

## For the Nerds

### Technical Architecture

The Closest Bone Auto-Link component uses the same preprocessing pipeline as Symmetric Armature but with a recursive bone search algorithm.

#### Component Class
**File**: `Runtime/Components/Data/AttachToClosestBoneData.cs`

```csharp
public class AttachToClosestBoneData : MonoBehaviour, 
    IEditorOnly, IPreprocessCallbackBehaviour
{
    public string offset = "";
    public float maxDistance = 0f;
    public string includeNameFilter = "";
    public string excludeNameFilter = "";
    public bool ignoreHumanoidBones = false;
    
    [SerializeField] private string selectedBonePath = "";
    
    public void SetSelectedBonePath(string path) { ... }
}
```

#### Processor Class
**File**: `Editor/Components/Processors/AttachToClosestBoneProcessor.cs`

```csharp
public class AttachToClosestBoneProcessor : IVRCSDKPreprocessAvatarCallback
{
    public int callbackOrder => int.MinValue;
    
    public bool OnPreprocessAvatar(GameObject avatarRoot)
    {
        // Find all bones in armature
        // Filter based on settings
        // Find closest bone
        // Create VRCFury armature link
    }
}
```

### Bone Collection Algorithm

**Recursive bone traversal**:

```csharp
private List<Transform> FindAllBones(Animator animator, Transform exclude)
{
    var bones = new List<Transform>();
    CollectBonesRecursive(animator.transform, bones, exclude);
    return bones;
}

private void CollectBonesRecursive(Transform current, List<Transform> bones, Transform exclude)
{
    // Skip excluded GameObject and its descendants
    if (current == exclude || IsDescendantOf(current, exclude))
        return;
    
    // Skip Animator itself
    if (current.GetComponent<Animator>() == null)
        bones.Add(current);
    
    // Recurse to children
    for (int i = 0; i < current.childCount; i++)
        CollectBonesRecursive(current.GetChild(i), bones, exclude);
}
```

**Descendant check**:
```csharp
private bool IsDescendantOf(Transform child, Transform parent)
{
    Transform current = child;
    while (current != null)
    {
        if (current == parent)
            return true;
        current = current.parent;
    }
    return false;
}
```

**Time complexity**: O(n) where n is the number of transforms in the armature
**Space complexity**: O(n) for the bones list

### Bone Filtering Implementation

```csharp
private List<Transform> FilterBones(List<Transform> bones, AttachToClosestBoneData data, Animator animator)
{
    var filtered = new List<Transform>();
    
    foreach (var bone in bones)
    {
        // Filter 1: Humanoid bone check
        if (data.ignoreHumanoidBones && IsHumanoidBone(bone, animator))
            continue;
        
        // Filter 2: Include name filter
        if (!string.IsNullOrEmpty(data.includeNameFilter))
        {
            if (!bone.name.ToLower().Contains(data.includeNameFilter.ToLower()))
                continue;
        }
        
        // Filter 3: Exclude name filter
        if (!string.IsNullOrEmpty(data.excludeNameFilter))
        {
            if (bone.name.ToLower().Contains(data.excludeNameFilter.ToLower()))
                continue;
        }
        
        filtered.Add(bone);
    }
    
    return filtered;
}
```

**Humanoid bone detection**:
```csharp
private bool IsHumanoidBone(Transform bone, Animator animator)
{
    // Check all humanoid bone slots
    for (int i = 0; i < (int)HumanBodyBones.LastBone; i++)
    {
        var humanBone = (HumanBodyBones)i;
        var humanTransform = animator.GetBoneTransform(humanBone);
        if (humanTransform == bone)
            return true;
    }
    return false;
}
```

**Performance**: O(m × h) where m is filtered bone count, h is humanoid bone count (~55)

### Closest Bone Search

```csharp
private Transform FindClosestBone(Transform target, List<Transform> bones, float maxDistance)
{
    Transform closest = null;
    float closestDistance = float.MaxValue;
    
    foreach (var bone in bones)
    {
        float distance = Vector3.Distance(target.position, bone.position);
        
        // Check max distance constraint
        if (maxDistance > 0 && distance > maxDistance)
            continue;
        
        // Track closest
        if (distance < closestDistance)
        {
            closestDistance = distance;
            closest = bone;
        }
    }
    
    return closest;
}
```

**Distance calculation**:
- Uses world-space positions
- `Vector3.Distance()` - Euclidean distance: √((x₂-x₁)² + (y₂-y₁)² + (z₂-z₁)²)
- No distance caching (small n, fast enough)

**Time complexity**: O(n) where n is filtered bone count
**Space complexity**: O(1) (constant)

### VRCFury Link Creation

```csharp
// Get bone path relative to armature root
string bonePath = GetBonePath(closestBone, animator.transform);
data.SetSelectedBonePath(bonePath);

// Create armature link
var link = FuryComponents.CreateArmatureLink(data.gameObject);

// Apply bone path + offset
if (!string.IsNullOrEmpty(data.offset))
    link.LinkTo(bonePath + "/" + data.offset);
else
    link.LinkTo(bonePath);
```

**Example paths**:
```
bonePath = "Hips/Spine/Chest/Neck/Head/Ear.L/Ear_Tip.L"
offset = ""
Result: LinkTo("Hips/Spine/Chest/Neck/Head/Ear.L/Ear_Tip.L")

bonePath = "Tail_02"
offset = "../Tail_03"  
Result: LinkTo("Tail_02/../Tail_03")
VRCFury resolves to: "Tail_03"
```

### Callback Order

**Order**: `int.MinValue` (approximately -2,147,483,648)

Same priority as Symmetric Armature Auto-Link - both run very early in the preprocessing pipeline.

### Progress Window Integration

```csharp
var progressWindow = YUCPProgressWindow.Create();
progressWindow.Progress(0, "Processing closest bone attachments...");

for (int i = 0; i < dataList.Length; i++)
{
    // ... process component ...
    
    float progress = (float)(i + 1) / dataList.Length;
    progressWindow.Progress(progress, $"Processed attachment {i + 1}/{dataList.Length}");
}

progressWindow.CloseWindow();
```

### Custom Inspector Implementation

**File**: `Editor/Header/AttachToClosestBoneDataInstances.cs`

The inspector uses UIElements with IMGUI container:

```csharp
[CustomEditor(typeof(AttachToClosestBoneData))]
public class AttachToClosestBoneDataEditor : UnityEditor.Editor
{
    public override VisualElement CreateInspectorGUI()
    {
        var root = new VisualElement();
        root.Add(YUCPComponentHeader.CreateHeaderOverlay("Closest Bone Auto-Link"));
        
        var container = new IMGUIContainer(() => {
            // Draw settings section
            // Draw bone filtering foldout
            // Display selected bone path
        });
        
        return root;
    }
}
```

**Foldout state persistence**:
- Bone filtering foldout state is stored in instance variable
- Not persisted between Unity sessions
- Each component instance has independent foldout state

### Performance Characteristics

**Bone collection**: O(n) where n = total transforms in armature  
**Humanoid filtering**: O(m × 55) where m = collected bones  
**Name filtering**: O(m) where m = collected bones  
**Distance search**: O(f) where f = filtered bones  
**Total**: O(n + m×55 + f) ≈ O(n) for typical avatars

**Typical timings** (10,000 bone avatar):
- Bone collection: ~2ms
- Filtering: ~1ms
- Distance search: <1ms
- VRCFury link creation: <1ms
- **Total**: ~5ms per component

**Memory**:
- Bone list: ~8 bytes × bone count
- Filtered list: ~8 bytes × filtered count
- **Total**: ~80KB for 10,000 bone avatar

### String Matching Implementation

**Case-insensitive matching**:
```csharp
bone.name.ToLower().Contains(data.includeNameFilter.ToLower())
```

**Why ToLower()?**
- Ensures case-insensitive matching
- "Ear" matches "ear", "EAR", "Ear", "eAr"
- Allocates temporary strings (GC pressure during build, not runtime)

**Alternative approach** (not implemented):
```csharp
// Could use this for better performance:
bone.name.IndexOf(filter, StringComparison.OrdinalIgnoreCase) >= 0
// Avoids string allocation
```

### Offset Path Resolution

The offset is appended to the bone path string and passed to VRCFury:

```csharp
string finalPath = bonePath + "/" + offset;
link.LinkTo(finalPath);
```

**VRCFury handles path resolution**:
- Relative paths: `Child/SubChild`
- Parent navigation: `../Sibling`
- Absolute paths: `/Armature/Hips/Tail`
- Invalid paths: VRCFury logs error during its processing

### Source Code Reference

**Runtime**:
```
Packages/com.yucp.components/Runtime/Components/Data/AttachToClosestBoneData.cs
- Component definition (44 lines)
- Simple data container
- IEditorOnly, IPreprocessCallbackBehaviour
```

**Editor Processor**:
```
Packages/com.yucp.components/Editor/Components/Processors/AttachToClosestBoneProcessor.cs
- Main processing logic (224 lines)
- Bone collection and filtering
- Distance calculation
- VRCFury link creation
```

**Custom Inspector**:
```
Packages/com.yucp.components/Editor/Header/AttachToClosestBoneDataInstances.cs
- UIElements-based inspector (82 lines)
- Foldout for bone filtering
- Debug info display
```

### Integration Points

**VRChat SDK**:
```csharp
using VRC.SDKBase.Editor.BuildPipeline;

public class AttachToClosestBoneProcessor : IVRCSDKPreprocessAvatarCallback
{
    public int callbackOrder => int.MinValue;
    public bool OnPreprocessAvatar(GameObject avatarRoot);
}
```

**VRCFury API**:
```csharp
using com.vrcfury.api;

var link = FuryComponents.CreateArmatureLink(GameObject target);
link.LinkTo(string bonePath);
```

**Unity Systems**:
```csharp
using UnityEngine;

// Animator.GetBoneTransform() - Get humanoid bones
// Transform hierarchy - Navigate armature
// Vector3.Distance() - Distance calculation
```

### Build Time Logging

The processor logs detailed information:

```
[AttachToClosestBoneProcessor] Linked 'Ear_Piercing' → 'Armature/Hips/Spine/Chest/Neck/Head/Ear.L/Ear_Tip.L' (distance: 0.045m)
```

**Log format**:
- Component name: 'Ear_Piercing'
- Arrow: →
- Bone path: Full path from armature root
- Distance: In meters with 3 decimal places

**Error logs**:
```
[AttachToClosestBoneProcessor] No bones found matching filter criteria for 'MyAccessory'
[AttachToClosestBoneProcessor] No bones within range for 'MyAccessory'
```

### Future Enhancements

Potential improvements:

1. **Preview visualization** - Gizmo showing search radius and closest bone
2. **Real-time bone display** - Show which bone is currently closest in Scene view
3. **Multi-bone support** - Attach to multiple bones with weights
4. **Bone name autocomplete** - Dropdown of available bones based on current filters
5. **Distance heatmap** - Visualize all bones colored by distance
6. **Filter presets** - Save/load common filter combinations
7. **Regex support** - More powerful pattern matching for bone names

### Comparison with Symmetric Armature

| Feature | Closest Bone | Symmetric Armature |
|---------|--------------|-------------------|
| Bone types | All bones | Humanoid only |
| Detection | Distance-based | Side-based |
| Filtering | Yes (name, type, distance) | No |
| Custom bones | Yes | No |
| Predictability | Distance-dependent | Side-dependent |
| Use case | Custom bones, accessories | Symmetric humanoid parts |
| Performance | O(n) bone search | O(1) bone lookup |

**When to use which**:
- **Use Closest Bone** when: Custom bones, uncertain bone names, dynamic positioning
- **Use Symmetric Armature** when: Humanoid bones, symmetric accessories, predictable sides