# File Size Optimization
As the first point of interaction between the actual HUD and the user, file size optimization/reduction was an important consideration in the development of Xhud. As such, various techniques for reducing file size while maintaining features and quality were developed/adopted in the making of Xhud.

## Reducing Custom Material Size
Probably the largest source of file size bloat in custom HUDs are custom materials, which are essentially image files called upon and manipulated by the game. These include: panels, backgrounds, buttons, icons, killfeed icons, etc. and can quickly add up. 
For example, the size of the materials folders in some common HUDs are: 
* 26MB HypnotizeHud (30MB total)
* 29MB BudHud (40MB total)
* 53MB PeachHud (65MB total)
* 84MB HexHud (90MB total)

Xhud's materials folder is ~3.5MB, Xhud's total size is ~5MB. With similar levels of custom materials as all the above, excluding HexHud's more complex reliance on custom materials (included as an outlier).

### VMT Panels
### Appropriate Pixel Density
### Appropriate Image Compression
When compressing images into VTFs using VTFEdit, developers have a variety of different compression formats to select from for the **Normal Format** and **Alpha Format**. Which of these is used is based on whether there is alpha (transparency) present in the source image. For details on each of the compression formats and guidelines on when each should be used, check out the **[Valve Developer Community wiki entry on VTFs](https://developer.valvesoftware.com/wiki/Valve_Texture_Format)**.  
I'll quickly run through some of the compression methods here, along with their resulting file size (using the dneg_images_v3 killfeed file as sample).
* **Source File .png: 174 KB | .tga: 2049 KB** (I ran the same test for both and got the same results, so source file format probably doesn't matter).  
.png is a lossless compression format and .tga is an uncompressed image format. This essentially means there should be no quality difference between these, but if you want to be thorough then sourcing from an uncompressed image is probably better practice, though I personally just use .png.
* **DXT5: 513 KB** This is a good general-purpose format, it has good compression and supports 8-bit alpha so transparent parts of images are fully supported.
* **DXT3: 513 KB** I was interested in this as an alternative to DXT5 as it boasts the same compression but with 4-bit alpha, so it could be more efficient. However, that does not seem to be the case, so just follow the VDC guidelines and use DXT5 instead.
* **DXT1: 257 KB** Same compression as DXT5, but no alpha. It is a good choice for TOTALLY non-transparent images, and is the Normal Format default for this reason.
* **DXT1_ONEBITALPHA: 257 KB** Similar to DXT1, accept it has a binary alpha channel. Useful if you don't use the entire canvas for your image but have a fully opaque image; if you do have translucent parts of your image you may get strange results. Honestly an under-utilized compression method.
* **BGRA8888 / ABGR8888: 2049 KB** In HUDs these two are interchangeable and both result in uncompressed file with 8-bit alpha. This could be desirable for extremely high quality images with full transparency, though I don't know of a real case of this being practical.
  
## Animation-State Customizations
## Eliminating Unused Parameters
### Unused VMT Parameters
* **[%keywords](https://developer.valvesoftware.com/wiki/%25keywords)** - Used to help with finding map materials in Hammer map editor, not custom HUDs.