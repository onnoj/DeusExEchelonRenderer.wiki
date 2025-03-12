(placeholder)
This is currently being written...

# Requirements
This guide assumes that:
* you have Deus Ex, RTX Remix and the renderer up and running. 
* you have the modding tools downloaded. They should be in the 'release' section and called 
DeusExEchelonRenderer-vX.X.XX-devtools.zip

# Dumping all textures and obtaining textureDump.json
A. Run Deus Ex with the commandline parameter -remixdev

![image](https://github.com/user-attachments/assets/7c8cb928-1a6a-4b1e-b8a9-b5bda1553411)



B. Start the game, go somewhere quiet, and click the following options in the debug menu:

![image](https://github.com/user-attachments/assets/1f0fbb64-88bb-4ab3-9fd0-ceb500d8e3aa)

You should see something like this:

![image](https://github.com/user-attachments/assets/b84171ae-c583-4b04-afa7-a705a1eba0c1)

> Option 1&2 output all textures each frame, so that the RTX Remix toolkit can pick them up in a single capture.
> Option 3 writes a file called ***textureDump.json***, which contains a lot of metadata about the textures and is used by our CLI tool.

C. Press alt+x, in the developer menu, go to the 'Enhancements' tab, disable 'Enable Enhanced Assets', and then click 'Capture Scene'

![image](https://github.com/user-attachments/assets/be2bdc43-61a4-4926-a484-0bffb00ffe74)


D. Close the game, now under <game>\System\rtx-remix\captures\textures, you should see all the .dds files:

![image](https://github.com/user-attachments/assets/2d41a0ba-776e-4b28-8135-7913243764c2)

E. At this point, you could follow the standard RTX Remix Toolkit workflow, as documented on https://www.nvidia.com/en-us/geforce/rtx-remix/
The idea is that modders can replace individual textures with better high-resolution ones, either made from scratch or upscaled.
Artistically speaking, re-authoring each and every single texture from scratch would yield the best results. Realistically, that would require a large team of artists. Read on how to do mass texture replacement.

# How to do mass texture replacement.

## About the CLI utility
**omniversehelper.exe** is a helper utility that can help with the organisation of textures, as well as the ingestion and assignment of textures in the RTX Remix toolkit. It currently has two modes of operation:
- copy
- ingest

Both modes of operation utilize the aformentioned textureDump.json file for input.
The ***Copy*** operation is used to copy and rename files, and is used to help organize workloads. It can be used for example to group all 'wood' textures together.
The ***Ingest*** operation is used to massively ingest and apply all texture overrides to the running RTX Remix Toolkit Omniverse session.

For example: ```omniversehelper.exe copy --jsondump="textureDump.json" --input="<deusexinstallfolder>\system\rtx-remix\captures\textures" --inputfilenameformat="%X.dds" --jsonfilter="path=(?i).*brick.*" --outputformat="${filename}" --output D:\deusextextures\original\brick\```
copies all 'brick' textures to the specified folder. 

Using the default arguments will copy all files to the output folder grouped by their package name. 

For example: ```omniversehelper.exe copy --jsondump="textureDump.json" --input="<DeusEx>\system\rtx-remix\captures\textures" --inputfilenameformat="%X.dds" --output tmp``` produces the following directory structure:

![image](https://github.com/user-attachments/assets/6f17672b-337e-4f18-b088-4065676d8faf)

The --outputformat argument allows you to use data from the json, in the resulting filename.
For example: ```omniversehelper.exe copy --jsondump="textureDump.json" --input="<DeusEx>\system\rtx-remix\captures\textures" --inputfilenameformat="%X.dds" --outputformat="${package}_${name}_${remixhash-hex}.dds" --output tmp``` would output everything in the 'tmp' folder with names such as DeusExItems.Skins_BlackMaskTex_6a23ac2d75c19b56.dds

***Note!*** The copy operation doesn't really care about the format of the file. The various ML texture generation tools might take .dds for input and output a .png with some kind of different name format. The CLI tool can extract the remixhash from the name and match it against its .json file.

## Tutorial
***Note!*** The tutorial will sometimes use placeholders in paths and commands. Make sure to replace, for example, <DeusExGameFolder> with the path to where Deus Ex is installed. Nothing else has to be substituted, things like "${filename}" are meant as-is.

### Preparation
* The tutorial assumes you've completed the previous steps, and now have the .json exported by the renderer and .dds files exported by the rtx remix runtime.
* Create a folder somewhere that can act as your workspace. All commands in this tutorial will be ran relative to this directory.
* Copy <game>\system\textureDump.json into your workspace.
* Download the latest devtools from the releases in GitHub, and extract omniversehelper.exe to <workspace>\tools\omniversehelper.exe.
* In this example I'll use PBRFusion3 from here, but, the principle is the same for other tools as well. I've extracted PBRFusion3 to <workspace>\tools\PBRFusion3_portable

### Organizing the textures we want to upscale
Use the following command to copy all Glass/Metal/Wood/etc textures into a folder that can be used with an upscaling tool, such as PBRFusion or PBRify.
```tools\OmniverseHelper.exe --jsondump=".\textureDump.json" --input="<DeusExGameFolder>\system\rtx-remix\captures\textures" copy --inputfilter="*.dds" -o import\raw --outputformat="${remixhash-hex}_${path}_${usize}x${vsize}.dds" --jsonfilter="path=(?i).*(Glass|Metal|Wood|Ceramic|Concrete|Earth|Electricity|Glass|Realistic|Signs|Sky|Stone|Stucco|TechMedium|Textile|Tile|Tiles|Tire|Wall_Objects|doors).*"```

### Upscale textures and generate texture maps
First off, open the RTX Remix Toolkit (if you don't have this installed, follow the instructions on NVidia's RTX Remix/Omniverse website).
If you haven't already, set up a new mod. I recommend creating a 'Remaster' based on the renderer's mod. That way your rtx mod inherits any fixes done in the renderer that require the renderer's rtx mod.

In this example, I set the project file location to <workspace>\rtx\DeusExRemixSampleMod.usda, and the Remix directory to <DeusExGameFolder>\System\rtx-remix

Once the project has loaded, simply leave it open and running in the background.

Next, run the CLI tool with the ingest command:
```tools\OmniverseHelper.exe --jsondump="textureDump.json" ingest --input="<path_to_upscaled_textures>"```
In the case of PBRFusion3, the generated textures are in <workspace>\tools\PBRFusion3_portable\ComfyUI\output.
Ingestion is a really slow process and can take hours depending on the number of textures.