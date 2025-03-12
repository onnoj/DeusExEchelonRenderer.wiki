(placeholder)

# Requirements
* This guide assumes that you have Deus Ex, RTX Remix and the renderer up and running. 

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
