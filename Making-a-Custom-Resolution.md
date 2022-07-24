# How to Make a Custom Resolution
### This is a bit of a tedious process, but it is not too technically difficult.
1. **Navigate to `xhud_suffix\resolutions\SELECT FROM HERE\make_your_own`.** There, you will find the four files you need to edit.
2. **Open `hudplayerhealth.res` to edit.** I recommend using **Notepad++** or some other kind of text editor more advanced than basic Notepad, but that will work.  

### hudplayerhealth.res
3. **Once you open `hudplayerhealth.res`, on the **most** indented line you will see a rather long math equation, copy the right of the equation and paste it into [Wolfram|Alpha](https://www.wolframalpha.com/).**  
Here is the equation: `(182-(31/320)*(1920-WIDTH))*((16/9)/(WIDTH/HEIGHT))`
4. **Replace `WIDTH` and `HEIGHT` with the width of your monitor resolution and the height of your monitor resolution (or the resolution you play TF2 at) then submit the equation to be solved.** For example: if my monitor resolution was 1600x900, I would edit my equation to look like:  
`(182-(31/320)*(1920-1600))*((16/9)/(1600/900))`
5. **Copy the result and paste it into the file, between the quotations to the LEFT of the equation you copied.** Continuing with the example of a resolution of 1600x900, the result was `151`, so on the respective line in my hudplayerhealth.res file would look like:  
`"HealthBonusPosAdj"	"151"	//HealthBonusPosAdj[+/-2]=(182-(31/320)*(1920-WIDTH))*((16/9)/(WIDTH/HEIGHT))`
6. **Now save hudplayerhealth.res, drag the entire `make_your_own` file to the `xhud_suffix\resolutions` folder, and launch TF2.**  
I recommend keeping reopening hudplayerhealth.res once moved, or keeping it easily accessible, as you'll need it later.
7. **Create an offline server to test in by opening console and typing `map itemtest`.**
8. **Once in the map, join either team and select any class.** I recommend soldier because he has a health value that is a nice number, but it doesn't matter.
9. **enter into console `sv_cheats 1` then subtract 1 from your current health (let's assume soldier) then enter into console `hurtme 199`, this will take you to 1hp.**
10. **If your health bar is empty add 1 to the value in hudplayerhealth.res until it no longer shows as empty, then go back 1. If it shows a sliver, subtract 1 until the health bar is empty.** Now if you resupply your health bar should be full.  
A helpful tip is that if you apply the "Dev Mode" customization, you can use the console command `hud_reloadscheme` to skip having to restart the game between edits (but you should disable this customization to protect other customizations once you are done editing).  
**Remember the final value, as it is used as a shortcut for the next couple equations.** 

### spectatortournament.res
11. **Open the `spectatortournament.res` file and repeat steps 3 and 4, adding the value from hudplayerhealth.res where instructed.** Continuing the example of 1600x900 resolution, the equation would look like:  
`151*(151/81)` the first "151" comes from hudplayerhealth.res, the second is part of the equation.  
12. **Repeat steps 5 through 7 (6 should already be done).**
13. **Now join red team and select any class, then once the "Waiting For Players" time ends, enter `sv_cheats 1; noclip` into console. Then fly in the direction of the bendy-hallway, through the wall, into the white-grid-patterned (dev texture) room.**
14. **Once in the dev textured room, enter `tf_bot_add 24; mp_tournament 1` into console. Then join spectator.** You should now see health bars for both teams on the left of the screen.
15. **You should see buffed players' health bars filled with white whenever they are fully buffed. If there is empty space, increase the value in spectatortournament.res until they are full. If they are overfilled decrease the value in spectatortournament.res.**  
You can use `hud_reloadscheme` to avoid having to restart TF2 every edit, though buff-bars will disappear until they are reset (usually after ~30 seconds medics will cycle through their targets and reset buffs).  
**Do not close out of the map once figuring out this value, as you'll be working in the same environment for targetid.res.**

### targetid.res
16. **Open the `targetid.res` file and repeat steps 3 and 4, adding the value from hudplayerhealth.res where instructed.** Continuing the example of 1600x900 resolution, the equation would look like:  
`151*(14/81)` where "151" is from hudplayerhealth.res.  
17. **Repeat step 5 and save your file.**
18. **Cycle through spectate targets to someone who is being buffed.** It is fine if they are not being healed continuously, just as long as they reach full buff repeatedly.
19. **You should see buffed player's health bars filled with blue whenever they are fully buffed. If there is empty space, increase the value in targetid.res. If they are overfilled, reduce the value in targetid.res.**
As with previous files, you can use `hud_reloadscheme` to avoid having to restart TF2 every edit.  
**You may close out of TF2, as edits matchmakingdashboard.res do NOT get to avoid restarting TF2.**

### matchmakingdashboard.res
20. **Open the `matchmakingdashboard.res` file.**  
21. **As noted in the file, there is no formula to get a close estimate for the value needed, you will need to guess and check I recommend first focusing on getting the button to appear on the screen, you can either start with some of the recommended guidelines, or add/subtract 200 until you see the button.** The aforementioned guidelines:  
5:4 `r-410`  
4:3 `r-440`  
16:10 `r-570`  
16:9 `r-665`  
21:9 `TBD`  

### You are now down, some values may need to be reevaluated and shifted 1-2 pixels after playing a few live games.