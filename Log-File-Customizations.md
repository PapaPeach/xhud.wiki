# Using Log Files For In-Game Selectable Customizations
Log file customizations or "Log-Base" customizations are used in Xhud as an evolution of the Animation-State customizations to achieve an in-game menu for selecting and applying customizations.  
Log file customization was made possible by two discoveries. The first discovery by [jooonior in December 2022](https://github.com/jooonior/tf2-loadouts-script/commit/ad9f0f25531aba57ba4a32d101abbf4da8ec14d2), was the ability to use the `sixense_write_bindings` and `sixense_clear_bindings` commands to clear .txt or .log files in the tf/cfg folder (sixense is limited to that folder). The second discovery by [JarateKing in January 2022](https://github.com/JarateKing/TF2-Hud-Reference/commit/65c0a93b2ede9824fb977710f605e2218eaeb906#diff-09b28fb59b7bfb850f98bd4f7f63c416de45e15a9a192991efbdba5182f01851), was the combination of Jooonior's sixense usage, `con_logfile`, and `#base` to generate lines of HUD code that could be used to select customization base files through in-game scripts.  
I proceeded to expand upon JareteKing's [Basefile Script Integration](https://github.com/JarateKing/TF2-Hud-Reference/blob/master/1-APPENDIX/BasefileScriptIntegration.md) to create an in-game interface for selecting resolution overrides, using a [method similar to JarateKing's](https://github.com/PapaPeach/xhud/wiki/Log-File-Customizations#log-base-implementation), then later to directly generate HUD code in a more [advanced method](https://github.com/PapaPeach/xhud/wiki/Log-File-Customizations#direct-log-implementation) for my customization selection panel.

# Log-Base Implementation
"Log-Base" has become the colloquial term for JarateKing's "Basefile Script Integration," this is also the simpler of the two instances of log file customization in Xhud, used for the resolution override selection panel. This is most intuitively understood as a multi-step process.
1. The original .res file contains a #base file path to a .txt file in the tf/cfg folder.
2. Upon execution of a script, manually or through a button, the .txt file in tf/cfg folder is cleared with `sixense_clear_bindings; sixense_write_bindings example.txt`. 
3. Generate the #base file in the .txt file using `con_logfile cfg/example.txt; echo #base ../folder/override.res`.
4. Close log file with `con_logfile ""` or with an invalid log file extension, like `con_logfile close.x` (useful within aliases where quotation marks can't be used).
5. Reload HUD for changes to take effect.

Note that steps 2-5 usually take place in one script and contain some extra setup commands for log files, for example the actual script might look more like:  
```
sixense_clear_bindings; sixense_write_bindings example.txt; con_timestamp 0; con_logfile cfg/example.txt; echo #base ../folder/override.res; con_logfile .x
```

In the case of Xhud's resolution selection, the main menu displays the selector panel upon initial install, where each button executes a command like the aforementioned one, with unique file paths to the respective resolution override. The initial display of the selector panel is simply done by having an overlay on the highest zpos of the main menu, which gets set to a visibility of 0 by each resolution override.

# Direct Log Implementation
A more complex implementation of JarateKing's original concept was developed by me for use in Xhud's in-game customization selection panel. This method differs from the method used for the resolution override in two major ways.

The first major difference is that the customization selection panel directly generates the code used for the HUD, rather than acting as a middle man by generating a base file path. The reason for this was to minimize the instances of #base as each instance takes time for the game to load the extra file, with in-game elements this can manifest in stutters in extreme cases. The direct generation of code also eliminates the need for individual files for every customization option. This does have the caveat that, because bits of HUD code are left out of the initial .res file, the missing values need to be generated for the HUD to function properly. Xhud achieves this by generating the missing default values when the user selects a resolution override, though a similar effect could be achieved with a [first-run config](https://github.com/JarateKing/TF2-Hud-Reference/blob/master/1-APPENDIX/Cfg.md#run-once-cfgs).

The second major difference from JarateKing's original concept and Xhud's own resolution selection is the "nonvolatile" storage of user selections. To better explain this:  
When the user generates the HUD code, that can be thought of as nonvolatile as it exists in an actual file. Meanwhile, the in-game selections of the user in aliases exist only in that instance of the game and are essentially wiped upon exiting the game. This is fine for the resolution selection as the user shouldn't need to remake selections frequently and the nonvolatile HUD code is the important bit; however, for customizations it would be a inconvenient to have to remake all your selections every time you wanted to change a single one. To solve this we handle the aliases in such a way that we can store selection aliases in a separate log file that executes when the user launches the game, effectively reloading the selections into volatile memory every time the game is launched. To provide context to how this process works:
### Defining Customizations
We firstly need to define customizations and the aliases responsible for storing, generating, and recalling user selections. Breaking down [xhud.cfg](https://github.com/PapaPeach/xhud/blob/release/cfg/xhud.cfg), we have **Save Aliases**, which are defined as null upon initial game launch, and are given values later only if needed. These look like:
```
alias x_scoreboard_dump ""
alias x_chatpos_dump ""
...
```
Next we define **Write Aliases**, which we define as our default HUD code values initially, and are overridden with values for customizations as needed. These look like:
```
alias x_scoreboard_write "echo ScoreboardMainBG{ypos 145 tall 234} RedPlayerList{tall 190} BluePlayerList{tall 190}"
alias x_chatpos_write "echo HudChat{ypos 25}"
...
```
Next we define our **Customization Aliases**, these do several things to tie everything together. They firstly print their selection to console for the user to view and for debugging purposes, then they redefine their respective **Save Alias** to their own alias, then they redefine their respective **Write Alias** to the customization values. These look like:
```
alias 9v9sb "echo 9v9 scoreboard loaded;alias x_scoreboard_dump echo 9v9sb;alias x_scoreboard_write echo ScoreboardMainBG{ypos 165 tall 189} RedPlayerList{tall 146} BluePlayerList{tall 146}"
alias 6v6sb "echo 6v6 scoreboard loaded;alias x_scoreboard_dump echo 6v6sb;alias x_scoreboard_write echo ScoreboardMainBG{ypos 190 tall 144} RedPlayerList{tall 101} BluePlayerList{tall 101}"

alias upperchat "echo upper left chat loaded;alias x_chatpos_dump echo upperchat;alias x_chatpos_write echo HudChat{ypos 25}"
alias lowerchat "echo lower left chat loaded;alias x_chatpos_dump echo lowerchat;alias x_chatpos_write echo HudChat{ypos r210}"
...
```
### Generating Customization Code
With our needed aliases defined we then need a way to use them to generate HUD code. In the case of Xhud we do this through a selection panel on the main menu. Each selectable button has an associated **Customization Alias** that is executed when the button is pressed using the `command` parameter.  
For example, the 9v9 Scoreboard customization button looks something like:
```
"Scoreboard9v9"
{
"ControlName"		"CExButton"
...
"Command"		"engine 9v9sb"
"actionsignallevel"	"2"
...
}
```
Note that the alias `9v9sb` does not generate the HUD code yet, that is done when the user is done selecting customizations and presses the "Save Customizations" button. The reason we do this at the end is that we write all of the HUD code through a single execution of [xhud_generate.cfg](https://github.com/PapaPeach/xhud/blob/release/cfg/xhud_generate.cfg), and it would be inefficient to execute that with every selection as we have to reload the HUD for changes to take effect anyway.  
Now to break down the contents of [xhud_generate.cfg](https://github.com/PapaPeach/xhud/blob/release/cfg/xhud_generate.cfg). We first clear the log file that stores our HUD code. We do this by clearing sixense bindings, then writing the blank binds to our log file; note that we specify it is a file with the extension ".txt" as files with the extension ".log" cannot be used as a base file. This looks like:
```
sixense_clear_bindings
sixense_write_bindings xhud_customizations.txt
```
We then execute a couple commands to ensure the log file writes correctly and "open" the log file we will write our customization code to. This looks like:
```
con_timestamp 0
con_logfile cfg/xhud_customizations.txt
```
Then we actually generate the HUD code. This uses a few tricks worth understanding.
* The top line of every file usually names the file path, for example: `"Resource/UI/MainMenuOverride.res"`. Interestingly, the content of this line does not matter, it just needs to exist to be a valid file.
* You can write multiple parameters on the same line as long as the format is ordered correctly, this is important as it means a single alias can contain all the values needed for customization code. This order is `parameter value parameter value...`
* You do not need any quotation marks in HUD code. Quotation marks are only needed if the value of a parameter contains spaces. This is most notable in colors, as it simply means you'll need to create color definitions in you scheme, such as: `red` instead of `255 0 0 255`. Conveniently you can not contain quotation marks in aliases and quotation marks will not appear in output of the `echo` command, which we use to print to our log file.

With that understood, the code for generating customization file replicates the required parts of usual HUD files being the file name, open bracket, and close bracket, then decompresses the user's selections to print the actual code. This looks like:
```
echo "x"
echo "{"
x_scoreboard_write
x_chatpos_write
...
echo "}"
```
Finally, we simply "close" the log file with:
```
con_logfile ""
```
### Saving Customizations Selections
The process of saving the user selections to nonvolatile memory is very similar to the process of generating the HUD code, just without the additional setup needed to satisfy the requirements for valid HUD files. Within [xhud_save.cfg](https://github.com/PapaPeach/xhud/blob/release/cfg/xhud_save.cfg), we first clear the log file we will store user selections in. This looks like:
```
sixense_clear_bindings
sixense_write_bindings xhud_customizations_selection.txt
```
Next, we ensure the log file is written properly and "open" it. This looks like:
```
con_timestamp 0
con_logfile cfg/xhud_customizations_selection.txt
```
Then, we print our **Customization Aliases** to the file for storage, calling our **Save Aliases** to do so. This looks like:
```
x_scoreboard_dump
x_chatpos_dump
...
```
Finally, we "close" our log file with:
```
con_logfile ""
```
### Tying It All Together
After the user selects their desired customizations through the in-game menu, they press the "Save Customizations" button. This button does a few things in order to ensure that the customization system works properly. First it executes [xhud_save.cfg](https://github.com/PapaPeach/xhud/blob/release/cfg/xhud_save.cfg), then [xhud_generate.cfg](https://github.com/PapaPeach/xhud/blob/release/cfg/xhud_generate.cfg), these ensure that the user selection is saved and that the HUD code is generated. Then, it triggers a HUD reload so that the changes take effect. This is done in one command parameter and looks like:
```
...
"Command"	"engine exec xhud_save; exec xhud_generate; hud_reloadscheme"
...
```
Additionally, from [valve.rc](https://github.com/PapaPeach/xhud/blob/release/cfg/valve.rc) we execute [xhud.cfg](https://github.com/PapaPeach/xhud/blob/release/cfg/xhud.cfg) every time the game launches. Once everything is defined by xhud.cfg, it calls to execute the log file we store user selections in (xhud_customization_selections.txt), this loads the user's selections back into volatile memory for the user's convivence.

# Fixing Multithreading Compatibility
For both Log-Base and Direct Log implementations, it is important to note that console output is **NOT** thread safe. Meaning, if multithreading is active commands executed one after the other wont always preserve their order. The effect of this is that if we try to save our customizations while the game is multithreaded, our customizations may degrade over repeated saves. A degraded save file will have multiple customization aliases on the same line and look something like:
```
command1
command2 command3
```
In this example `command1` and `command2` will run as expected, but `command3` will not be run and on the next save `command3` will be lost from the save file entirely.

Fortunately, the console command `mat_queue_mode` controls multithreading in TF2. By default it is set to `-1`, which automatically reverts TF2 to run on a single thread when on the main menu, and all reputable community configs keep this setting. Therefore, if we simply set our customization menu to only be accessible on the main menu, we wont encounter any issue with multithreading. If needed you can also force the user to use `mat_queue_mode -1` using valve.rc.  
If you want users to be able to access the customizaion menu while in game, you can achieve this by having the button to access the customizations menu also apply `mat_queue_mode 0` to force TF2 to run on a single thread, then have the button to save the customizations reapply `mat_queue_mode -1` after all saving operations have been done.

### [Technical Documentation Disclaimer](https://github.com/PapaPeach/xhud/wiki#technical-documentation-disclaimer)