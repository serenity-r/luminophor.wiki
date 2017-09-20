# Naming

> > “There are only two hard things in Computer Science: cache invalidation and naming things.”
> > 
> > — Phil Karlton
>
> — [Hadley Wickham](http://r-pkgs.had.co.nz/package.html)

In case naming becomes an issue:
* [Anthracene](https://www.zazzle.com/anthracene_t_shirt-235614484979255256)
* [Phosphene](https://www.merriam-webster.com/dictionary/phosphene)

# Roadmap/Changelog

The [phosphor](https://github.com/phosphorjs/phosphor) package was [forked](https://github.com/serenity-r/phosphor) to create a [client-side library](https://github.com/serenity-r/phosphor#phosphor).

The resulting `phosphor.js` file is incorporated in the `inst/htmlwidgets/lib/phosphorjs` directory [here](https://github.com/serenity-r/phosphorr/tree/master/inst/htmlwidgets/lib/phosphorjs).

If the library needs to be updated, read the workflow [here](https://github.com/serenity-r/phosphor#workflow).

# CSS Templates

Utilizing the following to toggle between templates:  http://ianjgough.com/jquery/add-and-remove-stylesheets-with-jquery/

Essentially, CSS files are being created for each template.  ID them, and then remove/add as needed to modify templates.  One big issue:  PhosphorJS appears to JS the heck out of widget placement, i.e. styles are set dynamically with every widget having an absolute position.  If you want to change sizes of elements (like taller nav), it can really throw things off, requiring your own JS solution to adjust everything appropriately.  Due to this pain in the arse, I will return to this issue later.

## Necessary vs. Sufficient

Very important issue that discusses necessary css styling (i.e. styling that doesn't have absolute sizes for widgets) vs. template styling that specifies widget sizes (which are located in the examples):  https://github.com/phosphorjs/phosphor/issues/247

Idea is to strip the template styles from the webpack library and include them separately.

# Example

```javascript
// Create BoxPanel
box = new phosphorjs.BoxPanel({ direction: 'left-to-right', spacing: 0 });

// Create DockPanel
var dock = new phosphorjs.DockPanel();

// Create ContentWidget (right now, uses predefined function)
var r1 = new phosphorjs.ContentWidget('Red');
var r2 = new phosphorjs.ContentWidget('Blue');

// Add widgets in appropriate places - this can be done in any order
dock.addWidget(r1);
dock.addWidget(r2);
box.addWidget(dock);

// Attach BoxPanel to el
phosphorjs.Widget.attach(box, $('#'+el.id).find(".phosphorr-shim")[0]);
```

# Adding Widgets

First, create the BoxPanel and DockPanel in the R console:

```r
phosphorr::phosphorr(elementId = "mybox")
```

Then, insert your HTML to create the element and widget.

```javascript
$("#mybox").append("<div id='steve'><div></div></div>");
var steve = new phosphorjs.Widget({node: document.getElementById("steve")});
```

Let's go ahead and attach it to the DockPanel now, even though it isn't fully initialized.  We can do this as PhosphorJS has its own reactive DOM, so if we make any changes to `steve`, it will automatically be updated in the DOM (slick!).

```javascript
HTMLWidgets.find("#mybox").getBox().widgets[0].addWidget(steve);
```

It should now show.  Let's now finish the initialization by adding the correct classes, title and flags:

```javascript
steve.addClass("content");
steve.addClass("green");
steve.title.label = "Steve";
steve.title.closable = true;
```

# Fullscreen Mode

Check this discussion:  https://github.com/phosphorjs/phosphor/issues/188

First, grab the dock.

```javascript
var myDock = HTMLWidgets.find("#mybox").getBox().widgets[0];
```

Then, set the dock to single-document mode, which will hide the tabs:

```javascript
myDock.mode = 'single-document';
```

How to change tabs?  Activate them!  To illustrate, we'll cycle through using a widget iterator.

```javascript
var myWidgets = myDock.widgets();
myDock.activateWidget(myWidgets.next());
myDock.activateWidget(myWidgets.next()); // Assumes two tabs
```

Now, we minimize back!  

```javascript
myDock.mode = 'multiple-document';
```

Problem is, it restores to tabbed layout (or original layout).  Need to use `saveLayout` and `restoreLayout` as follows.

```javascript
var myLayout = myDock.saveLayout();
myDock.mode = 'single-document';
myDock.mode = 'multiple-document';
myDock.restoreLayout(myLayout);
```