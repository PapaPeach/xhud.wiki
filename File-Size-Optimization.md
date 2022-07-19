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
### Unused VMT Parameters
* [$ignorez](https://developer.valvesoftware.com/wiki/$ignorez) - Disabled in TF2 to fix a texture exploit that created wallhacks.
* [%keywords](https://developer.valvesoftware.com/wiki/%25keywords) - Used in Hammer map editor, not custom Huds.