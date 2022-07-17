# Game Optimization
Game optimization refers to the optimization of certain aspects of the Hud to increase the average FPS of the user. Traditional understanding of Hud optimization has suggested that there is very little a Hud developer can do to _increase_ game performance through Hud editing. While this is mostly true, recent discoveries have pushed the possible performance benefits of custom Huds, slightly further than previously thought (still only around ~5%).
  
## "Optimize Mode"
Xhud includes a toggleable "Optimize Mode" (actually just `cl_hud_minmode 1`), which implements the commonly known Hud optimizations such as: not drawing the 3D player model (except when disguised), not drawing the Steam friends list on the main menu, and not drawing the Casual XP gained on the main menu.
### 3D Player Model
TODO
### Steam Friends List
TODO
### Casual XP Gained
TODO
  
## Animation Nullification
A recent development in the understanding of Hud optimization is animation nullification, where default animations are replaced with blank animations. This results in a performance improvement about equal to the aforementioned methods, essentially doubling what was previously thought to be possible with Hud optimizations.



# File Size Optimization
As the first point of interaction between the actual Hud and the user, file size optimization/reduction was an important consideration in the development of Xhud. As such, various techniques for reducing file size while maintaining features and quality were developed/adopted in the making of Xhud.

## Reducing Custom Material Size
Probably the largest source of file size bloat in custom Huds are custom materials, which are essentially image files called upon and manipulated by the game. These include: panels, backgrounds, buttons, icons, killfeed icons, etc. and can quickly add up. 
For example, the size of the materials folders in some common Huds are: 
* 26MB HypnotizeHud (30MB total)
* 29MB BudHud (40MB total)
* 53MB PeachHud (65MB total)
* 84MB HexHud (90MB total)

For comparison: Xhud's materials folder is ~3.5MB, Xhud's total size is ~5MB. With similar levels of custom materials as all the above, excluding HexHud's more complex reliance on custom materials (included as an outlier).

### VMT Panels
### Appropriate Pixel Density
### Appropriate Image Compression
  
## Animation-State Customizations
## Eliminating Unused Parameters



# Load Time Optimization
Primarily done through the consolidation of fonts and elimination of unneeded / unused fonts.