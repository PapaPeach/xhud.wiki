# Frequently Asked Questions
Please check to see if your question is answered by any of these responses before seeking assistance.

## How do I install Xhud?
Click **[here](https://github.com/PapaPeach/xhud/wiki/How-To-Install)** to be redirected to the "How To Install" page.

## Where's my friends list?
It is disabled due to Steam overlay doing its job better and it is a know cause of fps instability associated with friends coming online/offline. To reenable it, disable "Optimization Mode" using the button with a rocket icon on it and restart your game. The friends list should reappear and the rocket icon should be red, indicating the HUD is not fully optimized.

## Where's the little version of my character on my screen?
It only shows when disguised as spy due to it consuming ~10-30fps, and being unessential outside of checking disguises. To enable it full time, disable "Optimization Mode" using the button with a rocket icon on it and restart your game. The 3D Player Model should reappear and the rocket icon should be red, indicating the HUD is not fully optimized.

## Why doesn't the resolution select screen go away when I select a resolution?
You've probably renamed the HUD to something that is unsupported. The way the HUD detects if you've selected a resolution relies on the folder being named `xhud-release`, `xhud-development`, or `xhud`.

## My resolution is not an option, what do I do?
I would recommend rounding down to the nearest supported resolution with the same aspect ratio. This will have the side effect of making health bars display as _slightly_ more full than they should, but it will hide that better than rounding up.  
Alternatively, you can create your own resolution override using the template located along with the other resolution options, **[click here for instructions on how to do that](https://github.com/PapaPeach/xhud/wiki/Making-a-Custom-Resolution)**. However, that can be a tedious process and may be be intimidating if you've never customized a HUD before.

## Why don't you support more resolutions?
Xhud currently supports the 13 most popular resolutions, accounting for **[96.52% of reporting Steam users](https://store.steampowered.com/hwsurvey/Steam-Hardware-Software-Survey-Welcome-to-Steam)**. There is also a template with the equations to create your own custom resolution, if you would like. I had to draw the line somewhere, and this seemed like a very generous place to do so.

## Why do my customizations reset when I restart the game?
Most likely because you did not press "Save Settings" after selecting them.
There is a small chance that another mod in your `custom` folder is preventing the settings from being applied when the game runs, try removing everything from `custom` **except** Xhud.

## Does/will Xhud support Linux and/or Mac?
No, it does not. It is not currently planned to support Linux or Mac, but it is not strictly off the table.

