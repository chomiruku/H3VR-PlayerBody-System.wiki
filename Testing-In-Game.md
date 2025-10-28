# Testing Your PlayerBody In-Game

This guide will show you how to locally import and test your custom PlayerBody mod in H3VR using Thunderstore Mod Manager before publishing it.

---

## Quick Index
- [Prerequisites](#prerequisites)
- [Step 1: Launch Thunderstore Mod Manager](#step-1-launch-thunderstore-mod-manager)
- [Step 2: Select or Create a Profile](#step-2-select-or-create-a-profile)
- [Step 3: Import Your Local Mod](#step-3-import-your-local-mod)
- [Step 4: Launch Modded Game](#step-4-launch-modded-game)
- [Step 5: Test Your PlayerBody](#step-5-test-your-playerbody)
- [Next Steps](#next-steps)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before testing your PlayerBody, ensure you have:
- **Thunderstore Mod Manager** installed
- Your PlayerBody mod **built and packaged** as a `.zip` file
- **H3VR** installed on Steam
- Basic knowledge of navigating the game's VR interface

---

## Step 1: Launch Thunderstore Mod Manager

1. Open **Thunderstore Mod Manager** (also known as r2modman)
   
   ![2025-10-21 19-53-25-1](https://github.com/user-attachments/assets/db9ad821-7160-4405-857c-a70ec1477529)

---

## Step 2: Select or Create a Profile

1. Select **H3VR** from the game list
   
   ![selecth3vr](https://github.com/user-attachments/assets/baaddb5e-5e13-4e11-98e5-3abaa4ee74b0)

2. Choose an existing profile or create a new one:
   - **Option A:** Create a dedicated testing profile (recommended for clean testing)
   - **Option B:** Use an existing lightweight profile
   
   ![selectprofile](https://github.com/user-attachments/assets/3602ff90-00fc-4e14-afc1-bc18e580e4a4)

> **Tip:** Using a separate testing profile helps isolate issues and prevents conflicts with other mods.

---

## Step 3: Import Your Local Mod

1. In the main mod list view, click on **Settings**

2. Navigate to the **Profile** tab

3. Scroll down and click **Import Local Mod**

4. Click **Select File**

5. A new Overwolf icon will appear in your taskbar - this is the file picker window
   
   ![2025-10-21 20-00-52-1](https://github.com/user-attachments/assets/276cc6de-1ca1-4cdd-9af3-ce05cf2df296)
   
   ![overwolficon](https://github.com/user-attachments/assets/4a4408e3-81bd-413c-8531-4fc7d62406e7)

6. Navigate to your PlayerBody `.zip` file and double-click to select it

7. Confirm the import on the next screen

### Finding Your Mod File

Your built PlayerBody should be named in the format: `author-modname-version.zip`

**Example:** `chomilk-KudamakiTsukasa_PlayerBody-1.0.0.zip`

> **Tip:** Use a file search tool like [Everything](https://www.voidtools.com/) to quickly locate your mod file if you're not sure where it was built.

![2025-10-21 20-04-33-1](https://github.com/user-attachments/assets/0929a6a0-a580-403e-a98f-773b0fbfba83)

---

## Step 4: Launch Modded Game

1. In Thunderstore Mod Manager, click the **Start Modded** button
   
   ![startmodded](https://github.com/user-attachments/assets/b5dd0922-2e45-4ae8-b7bc-1f04645c8cb9)

2. Wait for H3VR to launch with your mods loaded

---

## Step 5: Test Your PlayerBody

### Equip Your PlayerBody

1. In VR, turn your **left hand** toward yourself to open the wrist menu
   
   ![Testbody-1](https://github.com/user-attachments/assets/1ca50a59-fdb2-4428-84f5-c13ae302ba4e)

2. Navigate to the **PlayerBody** section and select your custom body

### Test in a Scene

1. Load into the **Indoor Range** for testing
   
   ![Loadscene-1](https://github.com/user-attachments/assets/f605c5d6-f34c-47a1-8be8-ab6e4c4a6a88)

### Check Hand Positioning

1. Test hand tracking and positioning
2. Verify hands align correctly with controller positions
3. Check finger tracking (if applicable)
   
   ![Testhands-1](https://github.com/user-attachments/assets/bfec638e-45ff-409f-897f-c745e18758c4)

### Check Third-Person View

1. Spawn a spectator camera from the wrist menu
2. View your PlayerBody from different angles
3. Check for clipping, missing meshes, or texture issues
4. Test body movement and animations
   
   ![Testthirdperson-1](https://github.com/user-attachments/assets/690dbfec-fa32-432d-86d6-18ef0260558c)

### Testing Checklist

- [ ] PlayerBody appears in the mod list
- [ ] Body meshes load correctly without errors
- [ ] Textures and materials display properly
- [ ] Hands align with controllers
- [ ] No clipping through body parts
- [ ] Animations work smoothly
- [ ] Performance is acceptable (no frame drops)
- [ ] Body scales appropriately

---

## Next Steps

### If Testing is Successful
- Proceed to **[[Publishing]]** to share your PlayerBody with the community
- Consider creating preview images and a detailed description
- Write a changelog documenting features

### If Issues Are Found
- Note specific problems (screenshots help!)
- Return to Unity and make necessary adjustments
- Rebuild and retest using this guide
- Iterate until all issues are resolved

---

## Troubleshooting

### PlayerBody Doesn't Appear in Game
- Verify the mod imported successfully in Thunderstore
- Check the mod is enabled in your profile
- Ensure the `.zip` file structure is correct
- Look for errors in the BepInEx console (F5 in-game)

### Textures Are Missing or Pink
- Confirm all texture files are included in your mod package
- Check texture references in Unity before building
- Verify texture import settings in Unity

### Hands Are Misaligned
- Review hand bone positioning in Unity
- Check PlayerBody component settings
- Adjust hand offsets in the PlayerBody script

### Body Appears Distorted or Stretched
- Verify armature scale in Unity
- Check bone orientations
- Ensure model was properly rigged

### Game Crashes on Load
- Check BepInEx console logs for error messages
- Try disabling other mods to isolate conflicts
- Verify all dependencies are installed
- Ensure your Unity project was built with the correct version

### Performance Issues
- Reduce polygon count on your model
- Optimize textures (use smaller resolutions or compression)
- Check for unnecessary bones or components
- Test with a simpler PlayerBody to isolate the issue

### Can't Find the Built Mod File
- Check your Unity project's build output folder
- Default location: `YourProject/Build/`
- Search for `.zip` files in your project directory
- Ensure the build process completed without errors

---

*Need additional help? Check the main wiki or ask in the H3VR modding community Discord.*