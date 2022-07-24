# Using Animation-States for In-Game Customizations
A major development of Xhud is the implementation of an in-game customization menu, with very similar options to the more traditional / clunky #base customizations. This is accomplished by using the `testhudanim` command to call custom animations that manipulated the desired HUD elements to the desired state. Animation-state customization holds a few advantages and limitations compared to the traditional #base method, I'll discuss those and mitigation factors now to help you decide if this is something you should consider implementing.

### Benefits Of Animation-State Customization:
* More intuitive customization for the user.
* Once setup, it can be easier for the developer to add customizations.
* Full customization sets can be shared between users with simple drag+drop.
* Only the desired customizations are actually run, allowing for more possible customizations without running into the load time or stuttering issues associated with #base customizations.

### Limitations of Animation-State Customizations:
* Can have a steeper initial learning curve for developers.
* Resets with HUD reloads (`hud_reloadscheme`, toggling antialiasing, changing resolution, etc).
* Cannot effect menus and other out of game elements. By definition we are limited to what animations can manipulate.
* Animating elements that are manipulated by other animations requires special consideration.
* The file that settings are saved to (we'll get into that) has a maximum size of 1 MB.
* Customizations require `sv_cheats 1`, which can be done on the main menu without issue. This is hardly a limitation since #base requires more obtrusive measures...

### Mitigation Measures:
* Hopefully this wiki helps with the learning curve.
* `hud_reloadscheme` can be aliased over to prevent accidental executions and handled with a alternative reload command, such as **[this functionally identical reload](https://www.teamfortress.tv/61666/quick-er-hud-reload)** or `toggle mat_aaquality`. You can also add your trigger to load customizations after executing this command, though you will likely want to limit this to main menu due to the sv_cheats requisite.
* A little bit of thought can overcome most cross-animation issues, generally as long as you are using two different animation types (eg. SetVisible+FGcolor | SetVisible+SetPos | etc). I have yet to actually be limited by this, though it is imaginable.
* I've taken many steps to optimize the saving of settings, to the point where realistic estimates of how long it would take to fill the 1 MB file limit is around 7.5 years. So simply plan on pushing an update that changes the save file name every couple years.