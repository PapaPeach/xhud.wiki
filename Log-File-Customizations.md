# Using Log for In-Game Selectable Customizations
Log file customizations or "Log-Base" customizations are used in Xhud as an evolution of the Animation-State customizations to achieve an in-game menu for selecting and applying customizations.  
Log file customization was made possible by two discoveries. The first discovery by [jooonior in December 2022](https://github.com/jooonior/tf2-loadouts-script/commit/ad9f0f25531aba57ba4a32d101abbf4da8ec14d2), was the ability to use the `sixense_write_bindings` and `sixense_clear_bindings` commands to clear .txt or .log files in the tf\cfg folder (sixense is limited to that folder). The second discovery by [JarateKing in January 2022](https://github.com/JarateKing/TF2-Hud-Reference/commit/65c0a93b2ede9824fb977710f605e2218eaeb906#diff-09b28fb59b7bfb850f98bd4f7f63c416de45e15a9a192991efbdba5182f01851), was the combination of Jooonior's sixense usage, `con_logfile`, and `#base` to generate lines of HUD code that could be used to point select customization base files through in-game scripts.  
I proceeded to expand upon JareteKing's [Basefile Script Integration](https://github.com/JarateKing/TF2-Hud-Reference/blob/master/1-APPENDIX/BasefileScriptIntegration.md) to create an in-game interface for selecting resolution overrides, using a method similar to JarateKing's, then later to directly generate HUD code in a more advanced method for my customization selection panel.

# Log-Base Implementation
Used in resolution overrides.

# Log-Write Implementation
Used in customization menu.