# Hand Poses Guide

This guide documents all available hand poses for weapon and item interaction. Each pose is designed for specific types of objects and interactions within the system.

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

---

## Empty

The basic idle pose for holding nothing and doing nothing. This pose includes basic finger tracking on the hand, though the fingers don't interact with any objects in this state.

**Use Case:** Default hand state when not holding any items.

---

## Gun
![gun](https://github.com/user-attachments/assets/05fd663e-613b-4587-a752-c3377aabc604)

The basic gun pose for holding any type of firearm. This pose has a blend tree that allows for trigger pull animation.

**Use Case:** Primary grip for all gun types (pistols, rifles, submachine guns, etc.).

---

## Magazine

Standard pose for handling magazines of any type.

**Use Case:** Picking up, inserting, or removing ammunition magazines.

---

## Handguard

Designed for gripping two-handed firearms with a handguard. 

**Use Case:** Supporting hand grip on rifles and similar weapons.

**Note:** May not work optimally with attachable foregrips or weapons with non-standard foregrip/handguard configurations.

---

## HandgunSlide

![pistolslide](https://github.com/user-attachments/assets/479c5059-8184-47ed-b63b-c29fe0028553)

Specialized pose for grabbing and manipulating pistol slides.

**Use Case:** Pistol slides mostly.

---

## Bullet

Pose designed for handling individual bullets or stacked ammunition.

**Use Case:** Manual loading of individual rounds.

---

## PinnedGrenade

Specific grip pose for handling grenades that still have their safety pin attached.

**Use Case:** Holding grenades before pin removal.

---

## TopCover

Pose for grabbing the top cover of belt fed machine guns or similar.

**Use Case:** Reloading belt fed machine guns.

---

## DoubleHand

![offhand](https://github.com/user-attachments/assets/8081ef0e-29b2-4dfa-9dc4-744eda29609b)

Hand pose available for alternate hand when grabbing a weapon, particularly suited for pistols and one-handed weapons. 

**Use Case:** Supporting hand when dual-wielding or stabilizing one-handed weapons.

**Note:** Can be used on two-handed weapons, if a bit weird looking.

---

## ClosedBoltHandle

![rifleclosedbolthandle](https://github.com/user-attachments/assets/d3d29c7d-6bf4-465a-8d19-6d7da5ae4545)
![closedbolthandle2](https://github.com/user-attachments/assets/97712a3d-3b88-4c15-8a81-78d34c56082f)

Designed for charging handles on M16 or M4 style rifles and similar AR-pattern firearms.

**Use Case:** Operating rear-mounted charging handles on AR-platform weapons.

---

## ClosedBolt
![closedbolt](https://github.com/user-attachments/assets/6231dca5-5ba9-4050-a1fe-f74810793bdc)

Pose for AK-style charging handles or any charging mechanism that protrudes from the side of the weapon.

**Use Case:** Operating side-mounted charging handles (AK-47, AK-74, etc.).

---

## BoltActionHandle
![boltactionhandle](https://github.com/user-attachments/assets/cd81da93-ca96-4ff4-b9e8-2259d5616975)
![boltactionhandle2](https://github.com/user-attachments/assets/9b4584d6-eb7b-4907-8e69-aef80e1ac920)

Specialized pose for manipulating bolt action rifle handles.

**Use Case:** Operating bolt actions on rifles.

**Note:** Minor rotational issues may occur with bent bolt handle designs like those on a Mosin Nagant.

---

## TubeFedShotgunHandle

Pose designed for pump-action shotgun foregrips.

**Use Case:** Operating the pump mechanism on tube-fed shotguns.

---

## Additional Notes

- Some poses may require fine-tuning for specific weapon models or configurations