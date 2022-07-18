# How to Make a Custom Resolution
1. **Navigate to `xhud_suffix\resolutions\SELECT FROM HERE\make_your_own`.** There, you will find the four files you need to edit.
2. **Open `hudplayerhealth.res` to edit.** I recommend using **Notepad++** or some other kind of text editor more advanced than basic Notepad, but that will work.  
3. **Once you open `hudplayerhealth.res`, on the **most** indented line you will see a rather long math equation, copy the right of the equation and paste it into [Wolfram|Alpha](https://www.wolframalpha.com/).**  
Here is the equation: `(182-(31/320)*(1920-WIDTH))*((16/9)/(WIDTH/HEIGHT))`
4. **Replace `WIDTH` and `HEIGHT` with the width of your monitor resolution and the height of your monitor resolution (or the resolution you play TF2 at) then submit the equation to be solved.** For example: if my monitor resolution was 1600x900, I would edit my equation to look like:  
`(182-(31/320)*(1920-1600))*((16/9)/(1600/900))`