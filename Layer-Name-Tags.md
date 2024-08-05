
# **Note: This page is out of date.**  The [updated spec](https://github.com/adobe-photoshop/generator-assets/wiki/Generate-Image-Assets-Functional-Spec) is in the [generator-assets](https://github.com/adobe-photoshop/generator-assets) wiki.

## Generator

Generator is a JavaScript plugin that allows users to save layers, layer 
groups and smart objects as individual GIF, PNG, JPG or SVG. To turn on 
Generator, go to Prefs/Plugins and check the Generator setting, this 
launches the Generator plug in that runs in the background. The next step 
is to turn on Generator for the  current document, this is done by selecting 
File/Generate/Web Assets. This setting is sticky and will remain enabled for 
the given file until specifically turned off by deselecting Generate/Assets. 
The final step is to define the desired output by adding specific tags to 
the layer name.

## Layer Name Tags
The basic idea of the layer name tag is that adding a file format suffix 
(.png, .jpg, .gif and .svg) to the layer name tells Generator that this 
layer will be output as the file format. There are other tags to indicate 
size and quality. Where more than one version of a given layer is desired, 
multiple asset files can be generated from one layer by adding a second 
file name to the layer name (ex: foo.jg, foo.gif).

### Currently Supported Tags:
	
* PNG - .png(default value: .png32 which is 8 bits for alpha and 24 bits for color), .png8, .png24, .png32
* JPEG - .jpg(default value: 9/90%), .jpg(1-10), .jpg(1-100%)
* GIF - .gif
* SCALING - 1-n%, ___px x ___px 
	
### 	Examples:
	
*  `200% monkey.png, monkey.png` - produces a 2x and 1x asset.
*  `pogo.jpg10` - produces a 1x asset with max quality.
*  `400% tuning_fork.png, 250px x 250px tuning_fork.jpg40%` - produces a 4x asset and custom scaled asset with jpg compression.

## Saving Files
Generated assets will be saved in one of two places. For saved Photoshop files, 
Generator saves to an Asset folder created next to the parent file in the operating 
system. For unsaved Photoshop files, Generator saves to a Generic assets folder 
on the desktop. Saving the files is handled automatically by Generator, 
any changes to layers will be automatically updated in their respective assets. 
So once Generator is enabled, the assets folder should always be in sync with the 
parent file. If the assets folder or the parent file is moved, Generator will 
create a new Assets Folder.