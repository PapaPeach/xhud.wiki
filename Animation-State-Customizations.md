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