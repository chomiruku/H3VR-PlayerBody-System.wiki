# Converting MMD Models for Unity (Optional)

This guide covers the optional process of converting MMD (MikuMikuDance) models to Unity-compatible formats using Blender and the CATS plugin.

**Example Model:** This tutorial uses [菅牧 典](https://bowlroll.net/file/256374) by [ニク](https://bowlroll.net/user/590204)

---

## Quick Index
- [Step 1: Start Blender](#step-1-start-blender)
- [Step 2: Install CATS Plugin](#step-2-install-cats-plugin)
- [Step 3: Import Your Model](#step-3-import-your-model)
- [Step 4: Fix Model Issues](#step-4-fix-model-issues)
- [Step 5: Separate Meshes](#step-5-separate-meshes)
- [Step 6: Eye Tracking (Optional)](#step-6-eye-tracking-optional)
- [Step 7: Export to FBX](#step-7-export-to-fbx)
- [Next Steps](#next-steps)
- [Troubleshooting](#troubleshooting)

---

## Step 1: Start Blender

1. Launch **Blender 2.91-2.93** (these versions are compatible with CATS plugin)
   - If you have multiple Blender versions installed, find it at: `C:\Program Files\Blender Foundation\Blender 2.91\blender.exe`

2. Click **General** to dismiss the startup screen
   ![general](https://github.com/user-attachments/assets/f9edab2b-3cce-44ef-a3e3-cd05eef33b22)

3. Delete the default scene objects:
   - Press `A` to select all objects
   - Press `X` to delete them
   - Confirm the deletion
   
   ![deleteall](https://github.com/user-attachments/assets/2fe5851d-c892-483b-8122-f554dd1d6ec3)

---

## Step 2: Install CATS Plugin

The CATS (Cats Blender Plugin) is essential for importing MMD models and converting them to FBX format.

### Download CATS

1. Visit the [CATS Plugin GitHub repository](https://github.com/absolute-quantum/cats-blender-plugin)
2. Scroll down and click **Download** to get the `.zip` file
   
   ![downloadplugin](https://github.com/user-attachments/assets/00668b57-e2c1-4473-addd-fc45993611b5)

### Install the Plugin

1. In Blender, go to **Edit > Preferences** (top menu bar)
   
   ![prefmenu](https://github.com/user-attachments/assets/9e012def-c80b-4698-aebe-50575446e7d0)

2. Navigate to the **Add-ons** tab
3. Click **Install** and locate your downloaded CATS `.zip` file
   
   ![installaddon](https://github.com/user-attachments/assets/5d8425ef-f933-40e1-8f81-fe9dc67e81cc)

4. Search for "cats" in the add-ons list
5. Enable the plugin by checking the box next to **Cats Blender Plugin**
   
   ![enableplugin](https://github.com/user-attachments/assets/3bb057db-98e3-4820-adae-e6407209cbcc)

### Access CATS Panel

1. In the 3D Viewport, look for the small arrow on the right side of the screen
2. Click it to expand the sidebar (or press `N`)
   
   ![expandmenu](https://github.com/user-attachments/assets/8568997a-239f-48b0-84f8-2afe28510357)

3. Click the **CATS** tab to open the plugin interface
   
   ![expanded](https://github.com/user-attachments/assets/a3e93fde-9942-4c89-9eef-67afc09a9161)

4. You should see the CATS menu panel. If not, restart Blender and try again.
   
   ![seemenu](https://github.com/user-attachments/assets/93ce5db5-758e-40d6-ab15-f044e54d31a6)

---

## Step 3: Import Your Model

1. Extract your MMD model files to a folder
2. Locate the `.pmx` file (this is the main model file)
   
   ![pmxfile](https://github.com/user-attachments/assets/d5d0993e-6fda-4859-be36-cabf67d6bd08)

3. In the CATS panel, click **Import Model**
   
   ![clickimportmodel](https://github.com/user-attachments/assets/ee614fbb-2ecf-497b-964b-e0535cb46e21)

4. Navigate to your extracted files and select the `.pmx` file
5. Click **Import**
   
   ![clickimport](https://github.com/user-attachments/assets/d2759a0a-4408-43bb-859c-6d606f47fcbc)

6. After import, you should see:
   - A gray-shaded model in the 3D viewport
   - The model hierarchy in the Outliner (top-right panel)
   
   ![graymodel](https://github.com/user-attachments/assets/74d80ecc-5d9d-451b-9df4-0ef893eb64e7)

> **Note:** The model appears gray because textures aren't loaded in the default shading mode. This is normal.

---

## Step 4: Fix Model Issues

> **Content coming soon:** This section will cover common model fixes using CATS, including:
> - Fixing bone orientations
> - Correcting model scale
> - Merging duplicate bones
> - Removing unused vertex groups

---

## Step 5: Separate Meshes

For proper VR functionality with the PlayerBody system, you need to separate different body parts into individual meshes.

See the **[[Separating Meshes]]** wiki page for detailed instructions on:
- Separating head, body, and clothing meshes
- Organizing mesh hierarchy
- Naming conventions for VR compatibility

---

## Step 6: Eye Tracking (Optional)

> **Content coming soon:** This section will cover:
> - Setting up eye bone tracking
> - Configuring look-at targets
> - Testing eye movement
> - Exporting eye tracking data

---

## Step 7: Export to FBX

> **Content coming soon:** This section will cover:
> - CATS export settings
> - FBX export options
> - Saving your converted model
> - Verifying the exported file

---

## Next Steps

Once you've successfully exported your model, proceed to **[[Importing]]** to learn how to:
- Import the FBX into Unity
- Set up materials and textures
- Configure the avatar for VR

---

## Troubleshooting

### CATS Plugin Not Showing
- Verify you're using Blender 2.91-2.93
- Restart Blender after installing the plugin
- Check that the plugin is enabled in Preferences > Add-ons

### Model Imports as Gray/White
- This is normal - textures are not applied in Object mode
- Switch to Material Preview or Rendered view to see textures
- Textures will be properly applied when exporting to Unity

### Import Errors
- Ensure the `.pmx` file is not corrupted
- Check that all texture files are in the same folder as the `.pmx` file
- Try re-downloading the model if issues persist

### Need More Help?
If you encounter issues not covered here, please open an issue on the repository with:
- Your Blender version
- Screenshots of the error
- The model you're trying to convert (if publicly available)

---

*This guide is a work in progress. Sections marked "Content coming soon" will be updated as the documentation is completed.*