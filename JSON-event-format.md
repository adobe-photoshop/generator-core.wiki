- [Adobe Photoshop's Generator Core](https://github.com/adobe-photoshop/generator-core) -  _Plugin that initial JSON is created with_
- [JSON Event Format](https://github.com/adobe-photoshop/generator-core/wiki/JSON-event-format) -  _Tips and parameter definitions_
- [Generator Plugin](https://github.com/whcc/GeneratorPlugin) -  _WHCC plugin modifies Adobe Photoshop Generator Core_
- [Depot: Photoshop Directions](http://depot.int.whcc.com:8081/docs) - _Designer guide_
- [Depot: Shared Assets](http://depot.int.whcc.com:8081/product-assets) - _Patterns_


##First level
Most of the information in the first level of our JSON is not used for rendering.

Important parameters: 
- `layers`
- `bounds`

```javascript
{
  "version": "1.1.0",
  "timeStamp": 1427136800.777, 1970
  "count": 43, 
  "id": 310, 
  "file": "/Users/sm/Desktop/Love Haze/5x7 V Back.psd", 
  "bounds": { // In pixels, helps define width and height of product
    "top": 0,
    "left": 0,
    "bottom": 2175,
    "right": 1575
  },
  "selection": [
        31
    ],
  "resolution": 300, // Resolution in dpi
  "globalLight": { 
    "angle": 30,
    "altitude": 30
  },
  "generatorSettings": false, 
  "layers": {...
  }, // An array of layer objects
  "pluginVersion": "1.0.0" 
}

```

##Non-essential parameters _(for now)_

####index
Indicates what order a layer appears in the Photoshop document. _Akin to z-indexing._

```javascript
{ "index": 0 }
```

####visible

Indicates whether or not this layer was visible in Photoshop when exporting.

```javascript
{ "visible": false }
```

####type

Indicates layer type but does not always help us categorizes effectively for rending. ??? @scott check with ???

Options: layerSection, layer, shapeLayer, textLayer, adjustmentLayer, backgroundLayer

```javascript
{ "type": "layerSection" }
```

####path

Most of the information in `path` has been removed in the cleansing process. It contained x,y coordinates and path data of a shape. We are using an exported `svg` instead so the `bounds` here are a duplication of the layer bounds.

```javascript
"path": {
  "bounds": {
    "bottom": 93.0, 
    "left": 8.0, 
    "right": 163.0, 
    "top": 9.28125
  }
}
```

####name

This key can hold valuable information but is also stored in other parameters. 
- [Layer naming conventions](http://depot.int.whcc.com:8081/docs)

```javascript
{ "name": "COLOR.red LAYOUT.2" }
```

####clipped

This will only be `true` inside the `clippedLayers` parameter.

```javascript
"clipped": false,
"clippedLayers": [
  {
    "clipped": true,
    ...
  }
]
```

##Important parameters

####id
Unique layer number identifier **ADD SOMETHING ABOUT REVERSING THE LAYERS**

####bounds
```javascript
"bounds": { // In pixels
  "top": 0,
  "left": 0,
  "bottom": 2175,
  "right": 1575
}
```

####blendOptions, opacity

Only supporting `opacity` for now.
```javascript 
"blendOptions": {
    "opacity": {
        "value": 10,
        "units": "percentUnit"
    }
}
```

####color

Created while cleansing the json file. Takes the `name` parameter and parses out any color data associated with it. *Not nested in `fill`.*
```javascript
{ "color": "blue" }
```

####layout

Created while cleansing the json file. Takes the `name` parameter and parses out any layout data associated with it.
```javascript
{ "layout": 2 }
```

####photo
Only associated with photo layers.
```javascript
{ "photo": 1 }
```

#Layers


##Identifiying & rendering parameters
###Groups
- Represent folders from Photoshop
- Contains `layers`

```js
{
  "id": 56,
  "blendOptions": {
    "opacity": { // Optional, supporting opacity only
      "value": 49,
      "units": "percentUnit"
    },
    "mode": "passThrough" // Typical for groups, but not necessary for rendering
  },
  "layers": [ // Defines group layer
        ...
    ]
}

```

###Artwork
- One image file, `.png`, `.jpg` or `.svg`
```js
{
  "id": 72,
  "bounds": { // Placement information
    "top": 0,
    "left": 0,
    "bottom": 2175,
    "right": 1575
  },
  "asset": "72_calligraphy.png" // .jpg, .png, or .svg
  "blendOptions": { // Optional
    "opacity": { // supporting opacity only
      "value": 49,
      "units": "percentUnit"
    }
  }
}

```

###Photo
- Clipping `svg` shape 
- Link to the clipped marketing photo asset - _not needed for rendering_ 
- `photo` parameter

```javascript
{
  "id": 68,
  "bounds": { // Placement information
    "top": 0,
    "left": 0,
    "bottom": 1575,
    "right": 2175
  },
  "photo": 1, // Indicates photo layer
  "asset": "68_PHOTO_1.svg", // Clipping svg
  "blendOptions": { // Optional
    "opacity": { // supporting opacity only
      "value": 49,
      "units": "percentUnit"
    }
  }
}
```

###Pattern
- `fill` with a [shared asset pattern](http://depot.int.whcc.com:8081/product-assets) 
- `svg` that defines the shape being filled
- `clippedLayers`
 - Color information for pattern fill
 - Additional svg _not needed for rendering_
```javascript
{
  "id": 111,
  "bounds": { // Placement information
    "top": -352,
    "left": -164,
    "bottom": 1711,
    "right": 2494
  },
  "blendOptions": { // Optional
    "opacity": { // supporting opacity only
      "value": 49,
      "units": "percentUnit"
    }
  }
  "fill": {
    "pattern": {
      "name": "glitter_002.png" // Pattern name
    },
    "class": "patternLayer" // we need example with phase
  },
  "asset": "111_glitter.svg", // Shape svg
  "clippedLayers": [
    {
      "fill": { // Pattern color
        "color": {
          "red": 163.001,
          "green": 153.998,
          "blue": 59.003
        }
      }
    }
    ]
}
```
###Text
- `text` parameter
- `text.textKey` string of text
- `text.textClickPoint` represents upper left corner of textbox. This is calculated as a percentage of the canvas size.
- `text.boundingBox`...
- `text.bounds`
```javascript
{
    "id": 146,
    "bounds": {
        "top": 1134,
        "left": 421,
        "bottom": 1518,
        "right": 1155
    },
    "blendOptions": { // Optional ??? DO WE SUPPORT THIS
        "opacity": {  // supporting opacity only
            "value": 49,
            "units": "percentUnit"
        }
    }
    "text": {
        "textKey": "CHRISTINA + CHRISTOPHER\rare getting married!\r\rSEPTEMBER 25TH, 2015\r\rMINNEAPOLIS, MINNESOTA\rformal invite to follow",
        "textClickPoint": {
            "horizontal": {
                "value": 4.761905,
                "units": "percentUnit"
            },
            "vertical": {
                "value": 52.199357,
                "units": "percentUnit"
            }
        },
        "boundingBox": {
            "left": {
                "value": 82.9575,
                "units": "pointsUnit"
            },
            "top": {
                "value": -0.225051,
                "units": "pointsUnit"
            },
            "right": {
                "value": 259.04001,
                "units": "pointsUnit"
            },
            "bottom": {
                "value": 91.884961,
                "units": "pointsUnit"
            }
        },
        "bounds": {
            "left": {
                "value": 0,
                "units": "pointsUnit"
            },
            "top": {
                "value": -1.949921,
                "units": "pointsUnit"
            },
            "right": {
                "value": 342,
                "units": "pointsUnit"
            },
            "bottom": {
                "value": 94.154978,
                "units": "pointsUnit"
            }
        },
        "textStyleRange": [
            {
                "from": 0,
                "to": 45,
                "textStyle": {
                    "fontName": "Quicksand",
                    "fontStyleName": "Regular",
                    "size": {
                        "value": 13.000001,
                        "units": "pointsUnit"
                    },
                    "color": {
                        "red": 136.998746,
                        "green": 136.998746,
                        "blue": 136.998746
                    }
                }
            },
            {
                "from": 45,
                "to": 46
                // ...
            }
            // ...
        ],
        "paragraphStyleRange": [
            {
                "from": 0,
                "to": 24,
                "paragraphStyle": {
                    "align": "center"
                }
            }
            // ...
        ]
    }
}
```

