## What to capture
Capture any objects you want DOXEL to reconstruct in 3D, but bear in mind two things: (1) the best results depend on how varied the angles of capture are (so you need to be able to move around the object to capture all its faces), (2) there are exceptions to what can be captured.

## What not to capture
The exceptions of things not to capture are human faces and any objects revealing personal identification, such as license plates on vehicles. It is also not recommended to try and capture an object so big that only a portion of its faces can be photographed as the DOXEL solver will only be able to partially represent it.

## Capturing equipment
Basically any action camera, smart-phone or tablet camera can do the job. Our service is compatible with a large amount of general propose and professional cameras. For more information please take a look at the [Equipment](Equipment) page

## How to capture
Photographing for photogrammetry requires a different approach to regular photography.

**Parallax:** MOVE AROUND! Don’t stand still and turn your body: this won’t give the solver any sort of depth information. If you move in a 360 degree circle around an object, taking snaps every 10-20 degrees, as well as at several heights, you’re bound to leave no face un-photographed and also provide the solver as much information as possible. Remember: there is no actual limit to the number of pictures DOXEL will integrate into its solve, the only factor is time.

**Overlap:** you can’t just take random snaps of the scene and expect it to work out. In the end, you do have to be fairly methodical.

**Photograph all angles:** expect people to spin and zoom all around / through your object. That means if there’s a patch you don’t have any data for, people will see it. Try to get everything.

**Textures:** The material the objects in your scene are made of is **incredibly important**. Since the process relies on determining features common to several photos, it needs points or features to grab onto. Objects that are reflective (mirrors), very shiny (a metal teapot), or transparent (plastic, glass) will cause problems. Beware false points as well: specular highlights on shiny objects might seem like valid points, but as you move around the room, those points will “move” across the surface of the object and will throw off the solver. Try to make sure your scene has a lot of matte surfaces. There is a reason all photogrammetry demos are done of stone or marble statues. If your scene does have objects with “bad” materials, don’t worry…as long as it can find points to grab onto, DOXEL should be able to produce a solve.

**Scale:** reconstructing entire environments is totally possible, but be prepared to take a lot more photographs. Smaller objects require fewer images and the process will take less time.

**Minimize subject motion:** The software expects that everything in the scene is stationary when it analyze the scene. if objects move around, the assumption that features are in the same space between photographs will be false, and DOXEL will build a distorted model. Note that if you have a special camera rig setup, you don’t have to worry about motion because all the cameras fire at once!

**Controlled Environment:** Choose a place where no one is likely to interrupt or disrupt your setup. If a chair moves during your photography, it’s going to confuse DOXEL software.

**Burst:** If light conditions are good enough not to have motion blur, you can capture in burst mode thus ensuring optimal overlap and rotation.

Below is a list of methods used by our users to capture the best sequences in different environments:

### Small objects
Plants, small sculptures, fruit, furniture, tableware 
### 360° around the object

### Big objects
Buildings, monuments, statues, building facades 