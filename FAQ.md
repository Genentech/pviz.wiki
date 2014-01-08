### How to make features not starting on the left side?
There are some discussions wether the category/groups labels should be outside the drawing area, on the left. This pauses other problems (what to do with large category names? How to accomodate low resolution screens?). The solution is to add a <code>marginLeft:150</code> to have a margin of 150 pixels on the left
```
   var view = new SeqEntryAnnotInteractiveView({
              model : se,
              el : div,
              marginLeft:150
            });
```

### Browser is cool, but I need to have a SVG figure for a paper
Thanks to Mike Bostock (once more), install [svg crowbar](http://nytimes.github.io/svg-crowbar/). You can then open the saved file in inkscape or photoshop and be ready to be famous. 