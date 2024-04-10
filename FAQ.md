# Good To Know:
* Most of these tips assume that you are running with a different launcher executable. The original DeusEx.exe has various issues on modern operating systems, and I recommend to use Kentie's Deus Exe.
* If you are having issues with your mouse (for example, it's locked to a square, or otherwise non-responsive), disable 'Raw Input' in Deus Exe's options.
* Normally your config and log files are stored in the system folder, but, with Kentie's Deus Exe these are stored in your Documents folder; e.g. "%UserProfile%\Documents\Deus Ex"
* Make sure to extract _all_ files from the RTX Remix zipfile (this includes the .trex folder), and make sure to select the correct renderer in Deus Exe.

# FAQ
### The game doesn't start! What do I do?
* While the renderer works out of the box for most people, there can be bugs, and there can be issues with your specific installation of Deus Ex, or Windows installation or configuration. To troubleshoot, you could try running the game with this renderer but without RTX Remix (see next question). If all fails, it's best to install with a completely clean installation of the game.

### How do I check if the renderer runs fine without RTX Remix/Raytracing?
* In your Deus Ex System folder, temporarily rename NVidia's d3d9.dll file and start Deus Ex. If the game now starts (but doesn't before doing the renaming), then the issue might lie with RTX Remix, and not the renderer. It could be that the renderer needs to be updated, or it could be that there is a bug with RTX Remix. Please check the issues page for both this renderer and RTX Remix.

### I installed a different mod/renderer/etc and now this no longer works!
* Sometimes mods or renderers require you to make configuration changes. For example, [mmdanggg2/D3D9DrvRtx](https://github.com/mmdanggg2/D3D9DrvRTX/blob/77639519d56d97edc236df17dc64a269c46df6af/README.md) requires a hack to deusex.ini, which can cause issues with other mods. You can try to undo these types of configurations, but, if all fails, try a fresh installation of Deus Ex. Keep in mind that with Kentie's Deus Exe, the configuration files are stored in your user's Documents folder (ie "%UserProfile%\Documents\Deus Ex") so you may want to move/delete those as well (be careful of your save files).

### I'm using a texture mod but I only see the original textures in-game?
* The mod will likely need to be updated for use with RTX Remix, more information can be found here: https://www.nvidia.com/en-us/geforce/rtx-remix/ or the RTX Remix Discord (https://discord.gg/rtxremix)


### I want to play another mod, but, it doesn't work with this renderer.
* While the renderer doesn't currently support hot texture swapping (which is needed for some texture mods), it should work fine with everything else. The exception is when a mod heavily modified the game to a point where the renderer would also need ot be modded. The good news is that this renderer is open-source, so mod authors can update their mod with this renderer if neccesary and/or can provide fixes upstream to this repository if they want.