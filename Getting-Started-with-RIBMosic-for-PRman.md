NOTICE: This plug-in is rapidly changing and this information may not be 100% up to date with the current version.

So you want to get started using Pixar's renderman but you don't have access to Maya or one of the other supported programs than this plug-in is for you. Here are a few easy steps to install and set-up your first renderman scene.


Step 1: Download and install blender 2.71 or higher (older versions of blender may work but I have only tested versions 2.71 to 2.74).
![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step1.png)

Spet 2: Download and install pixar's renderman.

![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step2.png)

Step 3: Download the contents of this repository.

![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step3.png)

Step 4: Extract the contents of the repository and put the render_ribmosic folder in your blender plug-ins folder located at "Wherever-you-installed-blender/2.7x/scripts/addons" you can put the other folders from the repository in the plug-ins folder but I would recommend some place that you can easily remember the location of.

![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step4.png)

Step 5: Start up blender.

Step 6: Open the add-ons browser in the user preferences.

Step 7: Activate the RIBMosic add-on (If there are any errors at this point they will appear on your courser and in the blender console).

![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step7.png)

Step 8: Switch the renderer to RIBMosic.

![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step8.png)

Step 9: Sync the pipelines.

![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step9.png)

Step 10: Disable the Aqsis_core pipline and enable the Renderman_Core.

Step 11: Add the contents of the shader library and util_library to the pipelines and enable all of them. (Click the folder button beside the pipeline panel and navigate the shader_library folder inside there is a folder called renderman inside that there are files marked with the extension .rmp add all of them and do the same for the util_library folder also).

Step 12: Pin the appropriate panels to the render options panel.

![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step12.png)

Step 13: Set up the geometry as you would normally.

Step 14: Add a renderman shader to each object in the scene, lights too!

![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step14.png)
![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step14b.png)
![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/step14c.png)

Step 15: Press the render button.

Step 16 Tweak any settings you want to get a desirable output (Remember to save your work ;-) ).
![](https://raw.githubusercontent.com/MWY3510/Pictures-For-RIB-Wiki/master/Suzanne-step16.jpg)
