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
