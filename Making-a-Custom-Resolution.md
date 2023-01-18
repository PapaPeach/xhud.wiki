# How to Make a Custom Resolution
### This is a bit of a tedious process, but it is not too technically difficult.
**Alternatively, you can round up to the nearest supported resolution in your aspect ratio, health bars will just drain slightly too quick.**
1. **Navigate to `xhud_suffix\resolutions\make_your_own`.** There, you will find the file you need to edit.
2. **Open `override.res` to edit.** I recommend using **Notepad++** or some other text editor more advanced than Notepad, but that will work.  

### Personal Health Bar
3. **Under the section "HudPlayerHealth", you will see a rather long math equation, copy the the equation right of the equals sign and paste it into [Wolfram|Alpha](https://www.wolframalpha.com/).**  
Here is the equation: `(182-(31/320)*(1920-WIDTH))*((16/9)/(WIDTH/HEIGHT))`
4. **Replace `WIDTH` and `HEIGHT` with the width of your monitor resolution and the height of your monitor resolution (or the resolution you play TF2 at) then submit the equation to be solved.** For example: if my monitor resolution was 2000x1125, I would edit my equation to look like:  
`(182-(31/320)*(1920-2000))*((16/9)/(2000/1175))`
5. **Copy the result and paste it into the file, between the quotations to the LEFT of the equation you copied.** Continuing with the example of a resolution of 2000x1125, the result was `198`, so on the respective line in my hudplayerhealth.res file would look like:  
`"HealthBonusPosAdj"	"198"	//HealthBonusPosAdj[+/-2]=(182-(31/320)*(1920-WIDTH))*((16/9)/(WIDTH/HEIGHT))`
6. **Now save override.res, and launch TF2.**  
I recommend keeping override.res open, or keeping it easily accessible, as you'll continue editing it.
7. **Create an offline server to test in by opening console and typing `map itemtest`.**
8. **Once in the map, join either team and select any class.** I recommend soldier because he has a health value that is a nice number, but it doesn't matter.
9. **enter into console `sv_cheats 1` then subtract 1 from your current health (let's assume soldier) then enter into console `hurtme 199`, this will take you to 1hp.**
10. **If your health bar is empty add 1 to the value for "HudPlayerHealth" until it no longer shows as empty, then go back 1 so the bar shows as empty at 1hp. If it shows a sliver, subtract 1 until the health bar is empty.** Now if you resupply your health bar should be full.  
A helpful tip is that if you apply the "Dev Mode" customization, you can use the console command `hud_reloadscheme` to skip having to restart the game between edits (but you should disable this customization to protect other customizations once you are done editing).  

### Tournament Spectator Health Bars
11. **Under the section "HealthIcon", copy the equation right of the equals sign and paste it into [Wolfram|Alpha](https://www.wolframalpha.com/), and fill in the value you got for "HudPlayerHealth"** Continuing the example of 2000x1125 resolution, the equation would look like:  
`198*(151/81)`
12. **Repeat steps 5 through 7 (6 should already be done).**
13. **Now join red team and select any class, then once the "Waiting For Players" time ends, enter `sv_cheats 1; noclip` into console. Then fly in the direction of the bendy-hallway, through the wall, into the white-grid-patterned (dev texture) room.**
14. **Once in the dev textured room, enter `tf_bot_add 24; mp_tournament 1` into console. Then join spectator.** You should now see health bars for both teams on the left of the screen.
15. **You should see buffed players' health bars filled with white whenever they are fully buffed. If there is empty space, increase the value under "HealthIcon" until they are full. If they are overfilled decrease the value under "HealthIcon".**  
You can use `hud_reloadscheme` to avoid having to restart TF2 every edit if you've enabled Dev Mode, though buff-bars will disappear until they are reset (usually after ~30 seconds medics will cycle through their targets and reset buffs).  
**Do not close out of the map once figuring out this value, as you'll continue working in this file.**

### Target ID Health Bars
16. **Under the section "SpectatorGUIHealth", copy the equation right of the equals sign and paste it into [Wolfram|Alpha](https://www.wolframalpha.com/), and fill in the value you got for "HudPlayerHealth"** Continuing the example of 2000x1125 resolution, the equation would look like:  
`198*(14/81)`  
17. **Repeat step 5 and save your file.**
18. **Cycle through spectate targets to someone who is being buffed.** It is fine if they are not being healed continuously, just as long as they reach full buff repeatedly.
19. **You should see buffed player's health bars filled with blue whenever they are fully buffed. If there is empty space, increase the value under "SpectatorGUIHealth". If they are overfilled, reduce the value under "SpectatorGUIHealth".**
As with previous files, you can use `hud_reloadscheme` to avoid having to restart TF2 every edit.  
**You may now close out of TF2, as the upcoming steps do NOT get to avoid restarting TF2.**

### Main Menu "Game" Button
20. **Under the section "FindGameAnchor", follow the instructions in the file.** As noted in the file, there is no formula to get a close estimate for the value needed, you will need to guess and check I recommend first focusing on getting the button to appear on the screen, you can either start with some of the recommended guidelines, or add/subtract 200 until you see the button.  
The aforementioned guidelines:  
5:4 `r-410`  
4:3 `r-440`  
16:10 `r-570`  
16:9 `r-665`  
21:9 `TBD`  

### You are now done.