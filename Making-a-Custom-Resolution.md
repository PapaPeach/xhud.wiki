# How to Make a Custom Resolution
1. **Navigate to `xhud_suffix\resolutions\SELECT FROM HERE\make_your_own`.** There, you will find the four files you need to edit.
2. **Open `hudplayerhealth.res` to edit.** I recommend using **Notepad++** or some other kind of text editor more advanced than basic Notepad, but that will work.  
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
10. **If your health bar is empty add 1 to the value in hudplayerhealth.res until it no longer shows as empty, then go back 1.vIf it shows a sliver, subtract 1 until the health bar is empty.** Now if you resupply your health bar should be full.  
Remember this value, as it is used as a shortcut for the next couple equations.