# First Steps - H3VR Player Body Tutorial

This guide will walk you through setting up your development environment for creating custom player bodies in H3VR (Hot Dogs, Horseshoes & Hand Grenades). Whether you're a complete beginner or have some experience, this guide will get you started.

---

## Quick Index

- [Prerequisites](#prerequisites)
- [Step 1: Install Blender](#step-1-install-blender)
- [Step 2: Install Unity 5.6.7f1](#step-2-install-unity-567f1)
- [Step 3: Install Image Editing Software (Optional)](#step-3-install-image-editing-software-optional)
- [Step 4: Download the H3VR Player Body Template](#step-4-download-the-h3vr-player-body-template)
- [Step 5: Extract and Set Up the Unity Project](#step-5-extract-and-set-up-the-unity-project)
- [Step 6: Verify the Project Setup](#step-6-verify-the-project-setup)
- [Step 7: Optional Verification - Test Scene](#step-7-optional-verification---test-scene)
- [Next Steps](#next-steps)
- [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before beginning, ensure you have:
- A Windows PC (Unity 5.6.7f1 only runs on Windows)
- At least 10GB of free disk space
- Administrator privileges to install software
- The H3VR game installed (for optional testing)

---

## Step 1: Install Blender

Blender is a free 3D modeling software used to create and edit player body models.

### Installation Steps:
1. Visit the official Blender website: [https://www.blender.org/download/](https://www.blender.org/download/)
2. Download the installer for your operating system
3. Run the installer and follow the on-screen instructions

### Version Selection:
- **For most users**: Any recent version of Blender will work (3.x or 4.x recommended)
- **For MMD (MikuMikuDance) model users**: You **must** use **Blender 2.91** to **Blender 2.93** to ensure compatibility with the CATS Blender Plugin
  - Download Blender 2.91-2.93 from the [Blender archive](https://download.blender.org/release/)

> **Note**: If you're unsure, start with the latest version. You can always install 2.91 later if you decide to work with MMD models.

---

## Step 2: Install Unity 5.6.7f1

H3VR runs on Unity 5.6.7f1, so you must use this exact version to create compatible player bodies.

### Installation Steps:
1. Download **Unity Hub** from [unity.com](https://unity.com/download)
2. Install and open Unity Hub
3. Navigate to **Installs** in the left sidebar
4. Click **Install Editor** → **Archive** → **download archive**
5. On the Unity download archive page, find **Unity 5.6.7** (released March 2018)
6. Download and install **Unity 5.6.7f1** specifically

> **Important**: Make sure you install version **5.6.7f1** exactly. Other versions will not work correctly with H3VR's framework.

### During Installation:
- You can skip additional modules unless you want them for other projects
- The base Unity editor is all you need for H3VR player body development

---

## Step 3: Install Image Editing Software (Optional)

While not strictly required, image editing software is useful for creating and modifying textures for your player body.

### Recommended Options:
- **Photoshop** (paid subscription)
- **GIMP** (free, open-source) - [https://www.gimp.org/](https://www.gimp.org/)
- **Paint.NET** (free, Windows only) - [https://www.getpaint.net/](https://www.getpaint.net/)
- **Krita** (free, open-source) - [https://krita.org/](https://krita.org/)

> **Tip**: If you're just starting out, GIMP or Paint.NET are excellent free alternatives to Photoshop.

---

## Step 4: Download the H3VR Player Body Template

The template contains all the necessary scripts, assets, and project structure needed to create player bodies for H3VR.

### Download Steps:
1. [**Template download link will be provided here**]
2. Save the `.zip` file to a location you'll remember

---

## Step 5: Extract and Set Up the Unity Project

### Extraction:
1. Navigate to where you downloaded the template
2. **Right-click** the `.zip` file → **Extract All...**
3. Choose a destination folder (recommended: `Documents/Unity Projects/H3VR_PlayerBody`)
4. Ensure the path doesn't contain special characters or spaces (use underscores instead)

> **Important**: Avoid extracting to OneDrive, Google Drive, or other cloud-synced folders, as this can cause Unity to malfunction.

### Opening the Project:
1. Open **Unity Hub**
2. Click **Add** (or **Open** in some versions)
3. Navigate to the extracted template folder
4. Select the folder and click **Select Folder**
5. The project should now appear in your Unity Hub project list
6. Click on the project to open it with Unity 5.6.7f1

> **Note**: The first time you open the project, Unity will need to import and compile assets. This can take 5-10 minutes depending on your computer.

---

## Step 6: Verify the Project Setup

Once Unity has finished loading, import the game scripts and you should verify that everything is working correctly.

<img width="945" height="109" alt="image" src="https://github.com/user-attachments/assets/89edfcf4-9404-406b-8f72-37fc58248615" />

### Console Check:
1. In Unity, locate the **Console** window (usually at the bottom of the screen)
   - If you don't see it, go to **Window** → **Console**
2. Check for errors:
   - ✅ **Good**: No errors, or only minor warnings (yellow)
   - ❌ **Problem**: Red errors mentioning "type not found" or "import assembly-csharp"

### If You See Errors:
1. Click on the **Meatkit** tab at the top of the Unity window
2. Navigate to **Scripts** → **Import Game**
3. This will import the necessary H3VR game assemblies
4. Wait for the process to complete and check the Console again

> **Note**: You may need to have H3VR installed for this step to work properly.

---

## Step 7: Optional Verification - Test Scene

For a thorough verification that everything is working:

### Opening the Test Scene:
1. In the **Project** window (usually at the bottom), navigate to:
   ```
   Assets → pmx → KdmkTsks → tsukasa.unity
   ```
2. Double-click `tsukasa.unity` to open the scene

### Testing the Scene:
1. Click the **Play button** (►) at the top center of the Unity window
2. Check the **Console** for errors:
   - ✅ **Good**: No errors during play mode
   - ❌ **Problem**: Errors mentioning "type errors" or "hand config not found"
3. Click the **Play button** again to exit play mode

### If You Encounter Errors:
- Ensure you've completed Step 6 (Meatkit → Scripts → Import Game)
- Check that you're using Unity 5.6.7f1 exactly
- Verify the template was extracted completely

---

## Next Steps

Move on to **[[MMD to FBX]]** if you are going to be using an MMD model, or move on to **[[Separate sections]]** if you already have your own FBX model.

---

## Troubleshooting

### Common Issues:

**Unity won't open the project**
- Ensure you're using Unity 5.6.7f1 exactly
- Check that the project folder isn't corrupted or missing files
- Try re-extracting the template

**"Assembly-CSharp" errors**
- Run Meatkit → Scripts → Import Game
- Ensure H3VR is installed on your system

**Blender won't open .blend files from the template**
- Make sure you're using a compatible Blender version
- Try opening Blender first, then using File → Open

**Unity is extremely slow**
- Close unnecessary programs
- Ensure your antivirus isn't scanning the Unity project folder
- Move the project to an SSD if possible

---

## Additional Resources

- H3VR Discords: [Main](https://discordapp.com/invite/Hggg7wh) [Homebrew](https://discord.gg/83yTrfr)
- Unity 5.6 Documentation: [https://docs.unity3d.com/560/Documentation/Manual/](https://docs.unity3d.com/560/Documentation/Manual/)
- Blender Documentation: [https://docs.blender.org/](https://docs.blender.org/)