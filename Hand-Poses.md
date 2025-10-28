# Hand Poses Guide

This guide documents all available hand poses for weapon and item interaction. Each pose is designed for specific types of objects and interactions within the system.

Important to note that hand poses are not perfect, and these are generalised hand poses for every gun except for the guns that have specific subclasses (like derringers).

If there is a particular gun that looks weird, you can try to set a manual override for that pose, or if that type of gun has a special subclass in the game code, wait for an update for that pose.

For these bolt handles: ClosedBoltHandle ClosedBolt OpenBoltChargingHandle OpenBoltReceiverBolt OpenBoltRotatingChargingHandle, you can get away with using the same hand poses and ik targets and deactivating "follow gameobject rotation" for them as they all function the same visually (and certain guns use whichever bolt handle it feels like using).

## Quick Index

- [Empty](#empty)
- [Gun](#gun)
- [Magazine](#magazine)
- [Handguard](#handguard)
- [HandgunSlide](#handgunslide)
- [Bullet](#bullet)
- [PinnedGrenade](#pinnedgrenade)
- [TopCover](#topcover)
- [DoubleHand](#doublehand)
- [ClosedBoltHandle](#closedbolthandle)
- [ClosedBolt](#closedbolt)
- [BoltActionHandle](#boltactionhandle)
- [TubeFedShotgunHandle](#tubefedshotgunhandle)
- [Derringer](#derringer)
- [OpenBoltChargingHandle](#openboltcharginghandle)
- [OpenBoltReceiverBolt](#openboltreceiverbolt)
- [OpenBoltRotatingChargingHandle](#openboltrotatingcharginghandle)
- [LeverActionFirearm](#leveractionfirearm-leveractionfirearmunlocked)
- [LeverActionFirearmUnlocked](#leveractionfirearm-leveractionfirearmunlocked)
- [CappedGrenade](#cappedgrenade)
- [G11ChargingHandle](#g11charginghandle)
- [RPG7Foregrip](#rpg7foregrip)
- [Manual Overrides](#manual-overrides)

---

## Empty

The basic idle pose for holding nothing and doing nothing. This pose includes basic finger tracking on the hand.

---

## Gun
![Inspect2-1](https://github.com/user-attachments/assets/fd8922ab-ad4d-4c7c-8bc2-9bb719e7df37)
![Triggerdiscipline-1](https://github.com/user-attachments/assets/c868923e-7f92-4e0c-abf6-dd42b94d207c)
![Triggerpull-1](https://github.com/user-attachments/assets/9121ad86-ca46-4f53-b60e-3195b77861fc)

The basic gun pose for holding any type of firearm. This pose has a blend tree that allows for trigger discipline and trigger pull animation.

---

## Magazine

Standard pose for handling magazines of any type.

---

## Handguard
![Inspect-1](https://github.com/user-attachments/assets/44e8e835-366f-491d-b64f-106a91a23368)

Designed for gripping two-handed firearms with a handguard. 

**Note:** May not work optimally with attachable foregrips or weapons with non-standard foregrip/handguard configurations.

---

## HandgunSlide
![Handslide-1](https://github.com/user-attachments/assets/e8634b6c-8036-489b-9ae8-bd190e69539f)
![Handslide2-1](https://github.com/user-attachments/assets/1e4c13f8-9abf-4ff8-97f7-cfaee4009ed1)

Specialized pose for grabbing and manipulating pistol slides.

---

## Bullet

Pose designed for handling individual bullets or stacked ammunition.

---

## PinnedGrenade

Specific grip pose for handling grenades that still have their safety pin attached.

---

## TopCover
![Topcover1-1](https://github.com/user-attachments/assets/544c02a1-14e6-44ce-8b7f-aee5518c2523)
![Topcover31245-1](https://github.com/user-attachments/assets/4305fd96-682a-475a-9f94-e799abfa3ec0)

Pose for grabbing the top cover of belt fed machine guns or similar.

---

## DoubleHand
![Doublehanddistance-1](https://github.com/user-attachments/assets/fea26cc2-df37-4a02-9259-807070d1324b)
![Doublehandjerry-1](https://github.com/user-attachments/assets/b2de96f8-dff2-450c-9004-2b4d03db0a33)

Hand pose available for alternate hand when grabbing a weapon, particularly suited for pistols and one-handed weapons. 

You can either use JerryAr's double handed method (press trigger on offhand near main hand to switch to double handed), or make it automatic based on distance.

**Note:** Can be used on two-handed weapons, if a bit weird looking.

---

## ClosedBoltHandle
![Closedbolthandle-1](https://github.com/user-attachments/assets/14628607-b5be-403f-b334-5b8c35238f70)
![Closedbolthandle2123-1](https://github.com/user-attachments/assets/6cd864ae-0be0-4062-9e03-fa725681c681)
![Closedbolthandle21234-1](https://github.com/user-attachments/assets/76862600-8615-4cae-bade-5aa2508fdce0)

For charging handles on M16 or M4 style rifles and similar AR-pattern firearms. May activate on other guns such as the G3A3, so use a generalized hand pose and disable "follow game object rotation" and use template rotation offsets.

---

## ClosedBolt
![Closedbolt43824-1](https://github.com/user-attachments/assets/89bdea89-bcc5-46a7-8bdb-2d44f61595a0)
![Closedbolt488252-1](https://github.com/user-attachments/assets/71956b05-d54e-45c5-9ac4-1ab44a6c8e9b)
![Closedboltr12353-1](https://github.com/user-attachments/assets/90422e08-a4c8-4043-8e40-d3bb2e152b9f)

Pose for AK-style charging handles or any charging mechanism that protrudes from the side of the weapon. May activate on other guns such as the FAMAS, so use a generalized hand pose and disable "follow game object rotation" and use template rotation offsets.

---

## BoltActionHandle
![Boltaction12-1](https://github.com/user-attachments/assets/87a465d7-041d-4ce9-994b-af03d08515f7)
![boltactionhandle2](https://github.com/user-attachments/assets/9b4584d6-eb7b-4907-8e69-aef80e1ac920)

Specialized pose for manipulating bolt action rifle handles.

**Note:** Minor rotational issues may occur with bent bolt handle designs like those on a Mosin Nagant when using "follow gameobject rotation".

---

## TubeFedShotgunHandle
![Inspect3shotgun-1](https://github.com/user-attachments/assets/7535bf1f-26ab-4325-a4d5-0cf02be8f146)
![Shotgun1453-1](https://github.com/user-attachments/assets/09e607bf-419c-4c21-b97a-f65083338bea)

Pose designed for pump-action shotgun foregrips.

---

## LeverActionFirearm LeverActionFirearmUnlocked

![Leveraction-1](https://github.com/user-attachments/assets/7d19985f-a95e-4506-92e1-970975f1a72d)

Pose designed for lever action gun grips and when the lever is operated on lever actions.

Note: Hand does not follow the lever rotation and may have some clipping.

---

## Manual Overrides
![Krissvector-1](https://github.com/user-attachments/assets/e63063ab-870a-44c8-b83d-a2a582530d9b)

You can define custom hand poses for specific guns or gun families using pattern matching in the gripId field.

Pattern Syntax:
- EXACT:gunname:griptype       - Matches exact GameObject name (e.g., "EXACT:krissvector45:HandGuard")
- STARTSWITH:pattern:griptype  - Matches names starting with pattern (e.g., "STARTSWITH:krissvector:HandGuard")
- CONTAINS:pattern:griptype    - Matches names containing pattern (e.g., "CONTAINS:vector:HandGuard")
- griptype                     - Default grip (no pattern matching)

Matching Priority (most specific to least specific):
1. EXACT matches
2. STARTSWITH matches
3. CONTAINS matches
4. Default grip

Example Use Cases:
1. Vertical foregrip for Kriss Vector family:
- gripId: "STARTSWITH:krissvector:HandGuard"
- Will match: krissvector45, krissvector9mm, krissvector45acp, etc.

2. Single gun override:
- gripId: "EXACT:krissvector45:HandGuard"
- Will match: Only krissvector45 (exact GameObject name)

3. Generic vector family:
- gripId: "CONTAINS:vector:HandGuard"
- Will match: Any gun with "vector" in the name

All pattern matching is case-insensitive.

How to Set Up in Unity Inspector:
1. Add your default "HandGuard" grip mapping as usual
2. Create additional grip mappings for specific guns:
  - Set gripId to "STARTSWITH:krissvector:HandGuard" (or EXACT/CONTAINS)
  - Configure the IK target and animator parameter for this custom pose
  - Adjust rotation/position as needed for the vertical grip
3. When you grab a gun named "krissvector45", it will use the custom pose
4. When you grab other guns, they'll use the default "HandGuard" pose

![Auga1-1](https://github.com/user-attachments/assets/ed4b6273-ff2c-4a2f-b363-043cedf3d035)
> AugA1 Example (STARTSWITH:AugA1:Handguard)

![Carlgustaf-1](https://github.com/user-attachments/assets/5d78775e-d0ed-4195-a65f-8fb82ea78cff)
> Carl Gustaf Example (STARTSWITH:CarlGustafM2:Gun STARTSWITH:CarlGustafM2:Handguard)

![Minigun-1](https://github.com/user-attachments/assets/b0cd9ad3-05aa-4e9b-894e-82311d209513)
> Minigun example (STARTSWITH:minigun:Handguard)

---

## Additional Notes

- Some poses may require fine-tuning for specific weapon models or configurations