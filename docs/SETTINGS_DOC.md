# Settings Documentation

<p align="center">
  <img src="images/settings_window.png" alt="Settings Window"/>
</p>

Open Settings with the settings button in the main window. Changes are kept only when you click **SAVE**.

## Model Paths

**Auto Setup** fills these in for you. Change them only if you already have the files somewhere else. Leave a field empty to use the default location in the app's folder.

- ### SAM3D Repository:

    The SAM 3D Body source code folder (the one that contains the `sam_3d_body` folder). Auto Setup puts it in `sam-3d-body\` in the app's folder.

- ### SAM3D Checkpoint (.ckpt):
    
    SAM 3D Body's model file, `model.ckpt`. Its `model_config.yaml` must be in the same folder. Auto Setup puts both in `models\sam-3d-body-dinov3\`.

- ### SAM3D MHR Model (.pt):

    The body model SAM 3D Body uses, `mhr_model.pt`. When you choose a new checkpoint, this field fills itself in with `assets\mhr_model.pt` from the checkpoint's folder, if that file exists.

- ### MOGE2 Model (.pt):
    
    MoGe-2, the model that estimates the camera's field of view from the photo. Auto Setup puts it in `models\moge2\`.

- ### Output Location:
    
    Only standalone .glb exports are saved here. DCC exports go to a temp folder in the app's folder which is deleted after the app is closed.

    - Leaving it empty saves the output files next to its source image, in a `sam3d_output` folder.

    - The one DCC exception: a WebP photo, or a photo that's stored sideways and can only be displayed upright by reading it's tag, is saved here as an upright `<image>_background.png` for the camera background.

> [!NOTE]
> New model paths are used from the next **RUN**.

## General

- ### Render UI on GPU:

    *(OFF by default)*

    Draws the app's windows on the graphics card instead of the CPU. Applies from the next start.<br>
    **To avoid notorious UI bugs on Windows, it's switched off by default. If a window stays black, the app turns this off itself.**<br>
    The human reconstruction always runs on the GPU anyway.<br>

- ### Check for Updates at Startup:

    *(ON by default)*

    When the app starts, it asks online whether a newer version is out. If there is one, it tells you which, and you get the new installer from your purchase email or library. Nothing about you or your files is sent. Turn it OFF and the app makes no internet connection except for Auto Setup.

The others in this category apply to every destination except Daz Studio. They're used when the file is exported, so after a run you can change them, click **SAVE**, and click **EXPORT** to get a new file without running SAM3D again.

- ### Use Filename as Prefix:
    
    *(ON by default)*

    Names the person and the camera inside the exported .glb after the image's file name. For `photo.jpg`, you get `photo`, `photo_Rig` and `photo_Camera` instead of `SAM3D`, `SAM3D_Rig` and `SAM3D_Camera`. This helps you tell people apart when you bring several of them into one scene. The .glb's file name doesn't change. 

- ### Apply Pose Corrective Morphs:

    *(ON by default)*

    The mesh includes six pose corrective shape/morph keys, one per body part: `SAM3D_PoseCorrective_Head`, `_Torso`, `_LeftArm`, `_RightArm`, `_LeftLeg` and `_RightLeg`. They're the body model's fixes for the photo's pose: they keep the elbows, knees, shoulders and hips from losing volume. With all of them at 1, the mesh is exactly the one SAM3D recovered.

    This checkbox only sets their starting value (1 when ON, 0 when OFF). The keys stay in the file, so you can still change them later in your 3D app.

    Turn it OFF if you'll pose the figure far from the photo's pose. The fixes only suit the photo's pose and make other poses look wrong. To re-pose only one part, set just that part's key to 0 in your 3D app.

- ### Morph Body Shape to Match Source:

    *(ON by default)*

    The mesh includes a `SAM3D_BodyShape` shape/morph key. It morphs the body shape to match with the subject's body in source image such that it fit the silhoutte.

    This checkbox only sets its starting value (1 when on, 0 when OFF), so you can still change it later in your 3D app.

- ### Adjust Bones Scale to Match Source:

    *(ON by default)*

    - **ON:** the skeleton has the person's proportions (height, limb lengths) as SAM3D recovered them. 

    - **OFF:** it uses the MHR's standard skeleton with the same proportions for every image, so the hands and feet won't line up exactly with the photo.

## DCC

These apply to the **Blender** and **Cinema 4D** destinations, during the import. They don't change the standalone .glb.

- ### Configure Twist Joints:

    *(ON by default)*

    - **ON:**

        Sets up the rig's twist joints (the `*_proc` joints along the arms, legs and neck) so that they follow when you rotate the upper arm, wrist, thigh, foot or neck. 
    
        This spreads the twist along the limb, as the body model does, instead of twisting the skin at one joint. 
    
        In Cinema 4D, a Python tag on the rig does this. <br>
        In Blender, drivers do. <br>
        Both keep working in saved scenes, even without the plugin. 
    
    - **OFF:** 
        
        The twist joints keep the photo's pose and don't follow. 

- ### Keep ‘body_world’ Joint:

    *(OFF by default)* 

    The rig's top joint, `body_world`, only places the person in front of the camera. 
    
    By default, the plugin deletes it after the import, so `root` (the pelvis) becomes the top joint and the handle for moving the person.
    
    Deleting it doesn't move anything. You can turn this on to keep it. <br>
    The standalone .glb always keeps it.

## Daz

- ### Deepen Torso Bend:

    *(OFF by default)*

    Bends the lower back further so the shoulders and hands line up with the photo's pose. ON some poses the lower back can look unnatural.

    Used by **POSE TRANSFER**. After you change it and click **SAVE**, run **Apply SAM3D** in Daz Studio again to see the difference. You don't need a new RUN.

## Buttons

- ### Read Settings Guide:

    Opens this document.

- ### AUTO SETUP:
    
    Downloads whatever is missing (PyTorch, SAM 3D Body and its model files, DINOv3 and MoGe-2) into the app's folder, then fills in the paths above. 
    
    Paths that already point to valid files are kept, so only missing files are downloaded. 
    
    The Settings window closes, and the progress shows on the main window's button. To stop it, hover over that button and click **CANCEL**. It will delete any incomplete download from the cache.
    
    If the connection drops, the download is retried automatically. Files that finished downloading are kept, so running Auto Setup again only downloads what's still missing.

- ### SAVE:

    Saves your changes and closes the window.
