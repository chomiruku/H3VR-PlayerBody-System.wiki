# Hand Poses Reference Guide

This comprehensive guide documents all available hand poses for weapon and item interactions in the PlayerBody system. Each pose is designed for specific object types and interaction scenarios.

## Important Notes

**General Hand Pose Behavior:**
- Hand poses are generalized for broad weapon categories and may not be perfect for every variant
- Most weapons use generic poses unless they belong to special subclasses (e.g., Derringers)
- If your favourite weapon looks incorrect, consider using [manual overrides](#manual-overrides)

**Bolt Handle Poses:**
The following bolt handle types share similar visual behavior and can use the same hand pose configuration:
- `ClosedBoltHandle`
- `ClosedBolt`
- `OpenBoltChargingHandle`
- `OpenBoltReceiverBolt`
- `OpenBoltRotatingChargingHandle`

**Recommended Settings:** Use the same hand poses and IK targets with **"Follow GameObject Rotation" disabled**, as these bolt types function identically from a visual perspective (though individual guns may use different bolt handle implementations).

---

## Quick Index

**Basic Poses**
- [Empty](#empty)
- [Gun](#gun)
- [DoubleHand](#doublehand)

**Ammunition & Magazines**
- [Magazine](#magazine)
- [Bullet](#bullet)

**Weapon Components**
- [Handguard](#handguard)
- [HandgunSlide](#handgunslide)
- [TopCover](#topcover)

**Charging Mechanisms**
- [ClosedBoltHandle](#closedbolthandle)
- [ClosedBolt](#closedbolt)
- [OpenBoltChargingHandle](#openboltcharginghandle)
- [OpenBoltReceiverBolt](#openboltreceiverbolt)
- [OpenBoltRotatingChargingHandle](#openboltrotatingcharginghandle)
- [BoltActionHandle](#boltactionhandle)
- [G11ChargingHandle](#g11charginghandle)

**Special Weapons**
- [TubeFedShotgunHandle](#tubefedshotgunhandle)
- [LeverActionFirearm / LeverActionFirearmUnlocked](#leveractionfirearm--leveractionfirearmunlocked)
- [Derringer](#derringer)
- [RPG7Foregrip](#rpg7foregrip)

**Grenades**
- [PinnedGrenade](#pinnedgrenade)
- [CappedGrenade](#cappedgrenade)

**Advanced**
- [Manual Overrides](#manual-overrides)

---

## Basic Poses

### Empty

**Description:** The default idle pose when not holding any objects.

**Features:**
- Basic finger tracking enabled
- Neutral hand position
- Used as the base state before grabbing objects

---

### Gun

**Description:** The primary pose for holding any firearm, featuring dynamic finger animations.

**Features:**
- **Trigger discipline:** Finger rests alongside trigger guard when not firing
- **Trigger pull animation:** Animated finger movement when firing
- **Blend tree support:** Smooth transitions between idle and firing states

**Visual Examples:**

![Inspect2-1](https://github.com/user-attachments/assets/fd8922ab-ad4d-4c7c-8bc2-9bb719e7df37)
*Inspection pose*

![Triggerdiscipline-1](https://github.com/user-attachments/assets/c868923e-7f92-4e0c-abf6-dd42b94d207c)
*Trigger discipline (finger off trigger)*

![Triggerpull-1](https://github.com/user-attachments/assets/9121ad86-ca46-4f53-b60e-3195b77861fc)
*Trigger pull animation*

---

### DoubleHand

**Description:** Support hand pose for two-handed weapon gripping, particularly effective for pistols and one-handed weapons.

**Features:**
- Can be activated via **distance-based detection** (automatic) or **JerryAr's method** (press trigger on off-hand near main hand)
- Works with most weapon types, though may appear unusual on some two-handed weapons

**Visual Examples:**

![Doublehanddistance-1](https://github.com/user-attachments/assets/fea26cc2-df37-4a02-9259-807070d1324b)
*Distance-based activation*

![Doublehandjerry-1](https://github.com/user-attachments/assets/b2de96f8-dff2-450c-9004-2b4d03db0a33)
*JerryAr's trigger-based method*

---

## Ammunition & Magazines

### Magazine

**Description:** Standard grip pose for handling magazines of all types and sizes.

**Use Cases:**
- Detachable box magazines
- Extended magazines
- Drum magazines

---

### Bullet

**Description:** Precise grip pose for handling individual rounds or stacked ammunition.

**Use Cases:**
- Loading individual bullets
- Handling loose ammunition
- Stripper clip rounds

---

## Weapon Components

### Handguard

**Description:** Grip pose designed for supporting two-handed firearms via their handguard or forend.

**Limitations:**
- May not work optimally with attachable foregrips
- Can have issues with non-standard foregrip configurations
- Consider using [manual overrides](#manual-overrides) for weapons with unique handguard designs

**Visual Example:**

![Inspect-1](https://github.com/user-attachments/assets/44e8e835-366f-491d-b64f-106a91a23368)
*Standard handguard grip*

---

### HandgunSlide

**Description:** Specialized grip for manipulating pistol slides during weapon operation.

**Features:**
- Optimized for pinch grip on slide serrations
- Supports slide racking animations
- Works with most semi-automatic pistols

**Visual Examples:**

![Handslide-1](https://github.com/user-attachments/assets/e8634b6c-8036-489b-9ae8-bd190e69539f)
*Slide grip from side*

![Handslide2-1](https://github.com/user-attachments/assets/1e4c13f8-9abf-4ff8-97f7-cfaee4009ed1)
*Slide manipulation*

---

### TopCover

**Description:** Grip pose for operating top covers on belt-fed machine guns and similar systems.

**Use Cases:**
- Opening/closing feed covers
- Loading belt-fed ammunition
- Accessing internal mechanisms

**Visual Examples:**

![Topcover1-1](https://github.com/user-attachments/assets/544c02a1-14e6-44ce-8b7f-aee5518c2523)
*Top cover grip*

![Topcover31245-1](https://github.com/user-attachments/assets/4305fd96-682a-475a-9f94-e799abfa3ec0)
*Cover manipulation*

---

## Charging Mechanisms

### ClosedBoltHandle

**Description:** Grip pose for M16/M4-style charging handles and similar AR-pattern mechanisms.

**Important Notes:**
- May activate on other weapons (e.g., G3A3, HK-style rifles)
- **Recommended:** Disable "Follow GameObject Rotation" and use template rotation offsets for consistent behavior
- Use generalized hand positioning for broad compatibility

**Visual Examples:**

![Closedbolthandle-1](https://github.com/user-attachments/assets/14628607-b5be-403f-b334-5b8c35238f70)
*Standard charging handle grip*

![Closedbolthandle2123-1](https://github.com/user-attachments/assets/6cd864ae-0be0-4062-9e03-fa725681c681)
*Handle manipulation*

![Closedbolthandle21234-1](https://github.com/user-attachments/assets/76862600-8615-4cae-bade-5aa2508fdce0)
*Alternate angle*

---

### ClosedBolt

**Description:** Grip pose for AK-style charging handles and side-mounted charging mechanisms.

**Important Notes:**
- Designed for laterally protruding charging handles
- May activate on other weapons (e.g., FAMAS)
- **Recommended:** Disable "Follow GameObject Rotation" and use template rotation offsets

**Visual Examples:**

![Closedbolt43824-1](https://github.com/user-attachments/assets/89bdea89-bcc5-46a7-8bdb-2d44f61595a0)
*AK-style charging handle*

![Closedbolt488252-1](https://github.com/user-attachments/assets/71956b05-d54e-45c5-9ac4-1ab44a6c8e9b)
*Side manipulation*

![Closedboltr12353-1](https://github.com/user-attachments/assets/90422e08-a4c8-4043-8e40-d3bb2e152b9f)
*Charging motion*

---

### OpenBoltChargingHandle

**Description:** Grip pose for open-bolt weapon charging handles.

**Note:** This pose shares similar behavior with other bolt handle types. See [Important Notes](#important-notes) section for configuration recommendations.

---

### OpenBoltReceiverBolt

**Description:** Grip pose for directly manipulating exposed receiver bolts on open-bolt firearms.

**Note:** This pose shares similar behavior with other bolt handle types. See [Important Notes](#important-notes) section for configuration recommendations.

---

### OpenBoltRotatingChargingHandle

**Description:** Grip pose for rotating-style charging handles found on some open-bolt designs.

**Note:** This pose shares similar behavior with other bolt handle types. See [Important Notes](#important-notes) section for configuration recommendations.

---

### BoltActionHandle

**Description:** Specialized grip pose for operating bolt action rifle handles.

**Known Issues:**
- Minor rotational issues may occur with bent bolt designs (e.g., Mosin-Nagant) when "Follow GameObject Rotation" is enabled
- **Solution:** Disable rotation following for bent bolts or use manual overrides

**Visual Examples:**

![Boltaction12-1](https://github.com/user-attachments/assets/87a465d7-041d-4ce9-994b-af03d08515f7)
*Bolt handle grip*

![boltactionhandle2](https://github.com/user-attachments/assets/9b4584d6-eb7b-4907-8e69-aef80e1ac920)
*Bolt manipulation*

---

### G11ChargingHandle

**Description:** Specialized grip pose for the unique charging mechanism of the H&K G11 rifle system.

**Note:** Designed specifically for the G11's distinctive reciprocating charging handle design.

---

## Special Weapons

### TubeFedShotgunHandle

**Description:** Grip pose optimized for pump-action shotgun foregrips and pump handles.

**Features:**
- Designed for forward/backward pumping motion
- Works with most tube-fed shotgun designs
- Supports animated pump cycling

**Visual Examples:**

![Inspect3shotgun-1](https://github.com/user-attachments/assets/7535bf1f-26ab-4325-a4d5-0cf02be8f146)
*Pump grip inspection*

![Shotgun1453-1](https://github.com/user-attachments/assets/09e607bf-419c-4c21-b97a-f65083338bea)
*Pump action*

---

### LeverActionFirearm / LeverActionFirearmUnlocked

**Description:** Grip poses for lever action rifle operation in both locked and unlocked states.

**Known Limitations:**
- Hand does not dynamically follow lever rotation during operation
- Minor clipping may occur during lever cycling animation
- Works best with standard lever action designs

**Visual Example:**

![Leveraction-1](https://github.com/user-attachments/assets/7d19985f-a95e-4506-92e1-970975f1a72d)
*Lever action grip*

---

### Derringer

**Description:** Specialized grip pose designed specifically for derringer-style pocket pistols.

**Features:**
- Optimized for compact two-barrel designs
- Smaller grip profile than standard handgun pose
- Better finger positioning for miniature firearms

---

### RPG7Foregrip

**Description:** Grip pose specifically designed for the RPG-7's distinctive forward grip assembly.

**Features:**
- Optimized for the RPG-7's unique balance and weight distribution
- Works with the launcher's shield and trigger mechanism

---

## Grenades

### PinnedGrenade

**Description:** Grip pose for handling grenades that still have their safety pin attached.

**Features:**
- Secure grip to prevent accidental pin removal
- Positioned for safe handling and transport

---

### CappedGrenade

**Description:** Grip pose for handling grenades with safety caps or other protective covers.

**Features:**
- Accommodates various grenade cap designs
- Safe handling position

---

## Manual Overrides

Manual overrides allow you to define custom hand poses for specific weapons or weapon families, overriding the default poses.

### Why Use Manual Overrides?

- Some weapons have unique grip geometry that doesn't work well with generic poses
- Vertical foregrips, custom stocks, or unusual designs may need special positioning
- Fine-tune hand placement for specific weapon models

### Pattern Matching Syntax

Manual overrides use pattern matching in the `gripId` field:

| Pattern Type | Syntax | Description | Example |
|-------------|--------|-------------|---------|
| **Exact Match** | `EXACT:name:griptype` | Matches exact GameObject name | `EXACT:krissvector45:HandGuard` |
| **Starts With** | `STARTSWITH:pattern:griptype` | Matches names beginning with pattern | `STARTSWITH:krissvector:HandGuard` |
| **Contains** | `CONTAINS:pattern:griptype` | Matches names containing pattern | `CONTAINS:vector:HandGuard` |
| **Default** | `griptype` | Default grip (no pattern) | `HandGuard` |

**Matching Priority** (most to least specific):
1. EXACT matches
2. STARTSWITH matches
3. CONTAINS matches
4. Default grip

> **Note:** All pattern matching is **case-insensitive**.

---

### Setup Instructions

**Step 1: Add Default Grip**
- Configure your standard grip mappings as usual (e.g., "HandGuard")

**Step 2: Create Override Mapping**
1. Add a new grip mapping in the Unity Inspector
2. Set `gripId` using pattern syntax (e.g., `STARTSWITH:krissvector:HandGuard`)
3. Configure the custom IK target and animator parameter
4. Adjust rotation and position offsets as needed

**Step 3: Test**
- Grab the specific weapon to verify the custom pose applies
- Grab other weapons to confirm they use the default pose

---

### Practical Examples

#### Example 1: Kriss Vector Family (Vertical Foregrip)

**Goal:** Apply custom pose to all Kriss Vector variants
```
gripId: STARTSWITH:krissvector:HandGuard
```

**Matches:**
- `krissvector45`
- `krissvector9mm`
- `krissvector45acp`
- Any GameObject name starting with "krissvector"

![Krissvector-1](https://github.com/user-attachments/assets/e63063ab-870a-44c8-b83d-a2a582530d9b)
*Kriss Vector with custom vertical foregrip pose*

---

#### Example 2: Single Weapon Override

**Goal:** Override only one specific variant
```
gripId: EXACT:krissvector45:HandGuard
```

**Matches:**
- Only `krissvector45` (exact name match)
- Other Vector variants use default HandGuard pose

---

#### Example 3: Generic Family Match

**Goal:** Match any weapon with "vector" in the name
```
gripId: CONTAINS:vector:HandGuard
```

**Matches:**
- `krissvector45`
- `supervector`
- `vectorcarbine`
- Any GameObject name containing "vector"

---

#### Example 4: AUG A1 (Multiple Grips)

**Goal:** Custom main grip and foregrip for AUG A1 family
```
Primary Grip:  STARTSWITH:AugA1:Gun
Handguard:     STARTSWITH:AugA1:Handguard
```

![Auga1-1](https://github.com/user-attachments/assets/ed4b6273-ff2c-4a2f-b363-043cedf3d035)
*AUG A1 with custom dual grip configuration*

---

#### Example 5: Carl Gustaf Recoilless Rifle

**Goal:** Custom poses for both firing grip and support grip
```
Primary Grip:  STARTSWITH:CarlGustafM2:Gun
Support Grip:  STARTSWITH:CarlGustafM2:Handguard
```

![Carlgustaf-1](https://github.com/user-attachments/assets/5d78775e-d0ed-4195-a65f-8fb82ea78cff)
*Carl Gustaf with specialized launcher grips*

---

#### Example 6: Minigun (Heavy Weapon Support)

**Goal:** Custom support grip for minigun handling
```
gripId: STARTSWITH:minigun:Handguard
```

![Minigun-1](https://github.com/user-attachments/assets/b0cd9ad3-05aa-4e9b-894e-82311d209513)
*Minigun with custom heavy weapon support pose*

---

### Best Practices

**Use Broad Patterns First**
- Start with `STARTSWITH` for weapon families
- Use `EXACT` only when a specific variant needs different handling
- Reserve `CONTAINS` for very general matches

**Organize Your Overrides**
- Document which weapons use custom poses
- Keep a reference list of pattern strings
- Test with multiple weapon variants

**Performance Considerations**
- Exact matches are fastest
- Contains matches have the most overhead
- Use the most specific pattern that meets your needs

**Testing Checklist**
- [ ] Custom pose activates for target weapon
- [ ] Default poses still work for other weapons
- [ ] Hand rotation and position look natural
- [ ] IK targets align correctly
- [ ] No clipping or visual artifacts

---

## Additional Resources

### Finding GameObject Names

To find the exact name of a weapon GameObject for pattern matching:
1. Spawn the weapon in-game
2. Open the BepInEx console (F5)
3. Check the logs for weapon spawn events
4. Note the exact GameObject name (case doesn't matter for matching)

### Troubleshooting Hand Poses

**Hand position is off:**
- Adjust IK target position in Unity Inspector
- Check if "Follow GameObject Rotation" should be enabled/disabled
- Consider using rotation offsets

**Pose not activating:**
- Verify pattern syntax is correct
- Check that weapon GameObject name matches pattern
- Ensure grip mapping is added to PlayerBody component

**Clipping issues:**
- Adjust hand position and rotation offsets
- Try disabling "Follow GameObject Rotation"
- Consider creating a more specific manual override

---

## Contributing

Found a weapon that needs better hand poses? Consider:
- Creating a manual override configuration
- Testing with multiple weapon variants
- Sharing your configuration with the community
- Documenting which weapons benefit from the override

---

*This guide is maintained by the community. If you discover new hand pose configurations or improvements, please contribute them back to the wiki.*