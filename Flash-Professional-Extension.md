## Flash Version
* Flash Professional CS6

## How to modify and save library item
1. must reopen the file when you save from other file.
2. about item.timeline
when you use item.timeline to iterate the item contents, flash may create a copy of the real object, and it will not affect when save to file.
you must open it in edit window manually before or after you run the script.
In script you can do the same by call library.editItem.

```javascript
library.selectItem(item.name);
library.editItem(item.name);
```

Flash will make item.timeline as the main object and make the modification valid by:
* open it in edit window and close by edit other item.
* but when it is closed by back to scene, it will not take effects.
```javascript
dom.editScene(0);
```

## Common errors
1. undefined/null variable check and compare

when layer.parentLayer is undefined, follow will throw error.
```javascript
if (layer.parentLayer == skinsFolder) {
}
```
should check before compare.
```javascript
if (layer.parentLayer && layer.parentLayer == skinsFolder) {
}
```

2. undefined/null check

this will throw unknown error.
```javascript
if (layerIndexes == undefined) {
}
```
should be
```javascript
if (layerIndexes === undefined) {
}
```
or
```javascript
if (!layerIndexes) {
}
```

## About SpriteSheetExporter
The sprite sheet exported by SpriteSheetExporter is not fit the real size you could measure in Flash, it always 2~4(3) pixels bigger, so you must take it in mind when you want place it in position precisely.

You may recalculate pivot like this:
```javascript
//get sprite export size from JSON object
var ew = frame.frame.w;
var eh = frame.frame.h;
//get half of difference value between it and measured size
var ox = (ew-bounds.width)/2;
var oy = (eh-bounds.height)/2;
//recalculate the pivot
pivotX = -(bounds.left-ox) / (ew);
pivotY = -(bounds.top-oy) / (eh);
```
