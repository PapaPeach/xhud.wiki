# Using Log for In-Game Selectable Customizations
Log file customizations or "Log-Base" customizations are used in Xhud as an evolution of the Animation-State customizations to achieve an in-game menu for selecting and applying customizations.  
Log file customization was made possible by two discoveries. The first discovery by [jooonior in December 2022](https://github.com/jooonior/tf2-loadouts-script/commit/ad9f0f25531aba57ba4a32d101abbf4da8ec14d2), was the ability to use the `sixense_write_bindings` and `sixense_clear_bindings` commands to clear .txt or .log files in the tf/cfg folder (sixense is limited to that folder). The second discovery by [JarateKing in January 2022](https://github.com/JarateKing/TF2-Hud-Reference/commit/65c0a93b2ede9824fb977710f605e2218eaeb906#diff-09b28fb59b7bfb850f98bd4f7f63c416de45e15a9a192991efbdba5182f01851), was the combination of Jooonior's sixense usage, `con_logfile`, and `#base` to generate lines of HUD code that could be used to point select customization base files through in-game scripts.  
I proceeded to expand upon JareteKing's [Basefile Script Integration](https://github.com/JarateKing/TF2-Hud-Reference/blob/master/1-APPENDIX/BasefileScriptIntegration.md) to create an in-game interface for selecting resolution overrides, using a [method similar to JarateKing's](https://github.com/PapaPeach/xhud/wiki/Log-File-Customizations#log-base-implementation), then later to directly generate HUD code in a more [advanced method](https://github.com/PapaPeach/xhud/wiki/Log-File-Customizations#log-write-implementation) for my customization selection panel.

# Log-Base Implementation
"Log-Base" has become the colloquial term for JarateKing's "Basefile Script Integration," this is also the simpler of the two instances of log file customization in Xhud, used for the resolution override selection panel. This is most intuitively understood as a multi-step process.
1. The original .res file contains a #base file path to a .txt file in the tf/cfg folder.
2. Upon execution of a script, manually or through a button, the .txt file in tf/cfg folder is cleared with `sixense_clear_bindings; sixense_write_bindings example.txt`. 
3. Generate the #base file in the .txt file using `con_logfile cfg/example.txt; echo #base ../folder/override.res`.
4. Close log file with `con_logfile ""` or with an invalid log file extension, like `con_logfile close.x` (useful within aliases where quotation marks can't be used).
5. Reload HUD for changes to take effect.

Note that steps 2-5 usually take place in one script and contain some extra setup commands for log files, for example the actual script might look more like:  
`sixense_clear_bindings; sixense_write_bindings example.txt; con_timestamp 0; con_logfile cfg/example.txt; echo #base ../folder/override.res; con_logfile .x`

In the case of Xhud's resolution selection, the main menu displays the selector panel upon initial install, where each button executes a command like the aforementioned one, with unique file paths to the respective resolution override. The initial display of the selector panel is simply done by having an overlay on the highest zpos of the main menu, which gets set to visible=0 by the each resolution override.
# Log-Write Implementation
Used in customization menu.