This wiki page is to keep track of the trials-and-errors in exploring different implementations of the phosphorr package in Shiny.  Ideally, as our implementation of phosphorjs is flex-based, I would like to be able to specify all widgets in the UI (using similar things as [fillRow/fillCol](https://shiny.rstudio.com/reference/shiny/latest/fillRow.html), which allow for a `flex` argument).  The difficulty is I want to rely on PhosphorJS to create the elements in the DOM and bind them appropriately.  This goes counter to Shiny UI, however, which would ideally create the elements themselves.  Even IF it created the elements, it would still need to bind them appropriately to PhosphorJS.  This makes it sound like it should be an input or output object, which has binding and rendering bits.  This is why the current implementation is using [HTMLWidgets](https://www.htmlwidgets.org/), as there is a render bit.  Problem is, we then have to render things in the server, which is not ideal.  Here are the options explored, all of which use HTMLWidgets:

The UI for all examples below:

```r
phosphorrOutput("pjsbox", height="90vh")
```

# Widgets created via an event (like a button press)

See `shiny-dashboard-test.R`.

```r
server <- function(input, output, session) {
  set.seed(122)
  histdata <- rnorm(500)

  output$pjsbox <- renderPhosphorr({
    phosphorr()
  })

  observeEvent(input$btn, {
    ns <- NS(input$btn)

    phosphorrProxy("pjsbox") %>%
      addWidget(id = paste0('widget', ns('slider')),
                ui = sliderInput(ns('slider'), "Number of observations:", 1, 100, 50),
                title = "Slider") %>%
      addWidget(id = paste0('widget-', ns('plot')),
                refwidget = paste0('widget', ns('slider')),
                insertmode = "split-right",
                relsize = 0.6,
                ui = plotOutput(ns('plot')),
                title = "Histogram")

    output[[ns('plot')]] <- renderPlot({
      mydata <- histdata[seq_len(input[[ns('slider')]])]
      hist(mydata)
    })
  })
}
```

# Widgets created automatically in server

See `on-flushed.R`.

This is moving in the right direction, as we want widgets to load automatically.  Still in the server, though.  Also note that the `observer` is necessary for the `sliderInput` widget to load properly.  Finally, it is probably best to use `observeEvent` with the argument `once = TRUE` just to be sure this doesn't get called again.


```r
server <- function(input, output, session) {
  set.seed(122)
  histdata <- rnorm(500)

  output$pjsbox <- renderPhosphorr({
    phosphorr()
  })

  session$onFlushed(function() {
    observe({
      phosphorrProxy("pjsbox") %>%
        addWidget(id = 'widget-myslider',
                  ui = sliderInput('myslider', "Number of observations:", 1, 100, 50),
                  title = "Slider") %>%
        addWidget(id = 'widget-myplot',
                  refwidget = 'widget-myslider',
                  insertmode = "split-right",
                  relsize = 0.6,
                  ui = plotOutput('myplot'),
                  title = "Histogram")
    })
  })

  output$myplot <- renderPlot({
    req(input$myslider)
    mydata <- histdata[seq_len(input$myslider)]
    hist(mydata)
  })
}
```

# Widgets created automatically in server in `renderPhosphorr` function

See `on-init.R`.

The difficulty here is that the `addWidget` function was overloaded to accept output from `phosphorr()`.  What
`addWidget` does in this case is simply update the initialization data that eventually gets fed to the HTMLWidget `renderValue` function.  This means that if you want to embed UI into the newly created widget, we have to do that from JavaScript.  Thus, the ui gets converted via `htmltools::doRenderTags` to HTML.  This can cause problems for certain Shiny widgets, as this process bypasses their natural render functions (even if `bindAll` and `unbindAll` are used). I think this is because the addition of dependencies is ignored/stripped from the tags object, and in the case of `sliderInput`s for example, JavaScript files are added (ionrangeslider). To overcome this issue, it is advised to put most (if not all) ui for a widget into a `uiOutput` and then use `renderUI` to display it.

```r
server <- function(input, output, session) {
  set.seed(122)
  histdata <- rnorm(500)

  output$pjsbox <- renderPhosphorr({
    phosphorr() %>%
      addWidget(id = 'widget-myslider',
                ui = uiOutput("myslider"),
                title = "Slider") %>%
      addWidget(id = 'widget-myplot',
                refwidget = 'widget-myslider',
                insertmode = "split-right",
                relsize = 0.6,
                ui = plotOutput('myplot'),
                title = "Histogram")
  })

  output$myslider <- renderUI({
    sliderInput('myslider', "Number of observations:", 1, 100, 50)
  })

  output$myplot <- renderPlot({
    req(input$myslider)
    mydata <- histdata[seq_len(input$myslider)]
    hist(mydata)
  })
}
```

# Widgets created in UI with dummy elements, then use DOM events to update

The idea is to create the UI the normal way with attributes set to desired initializations (like sizes and reference widgets). Then, in JavaScript, we set up listeners for the DOM (using [Mutation Observers](https://itnext.io/mutation-observers-to-the-rescue-c73e786158c0) - also see [this StackOverflow post](https://stackoverflow.com/questions/20156453/how-to-detect-element-being-added-removed-from-dom-element/20156615)) so that when it detects these new elements are added, it binds things appropriately to PhosphorJS.  I didn't implement this as (1) it seemed a little sketchy, (2) I was worried about performance, and (3) it is not supported in IE10.

I'm sure I will try this in the future as I think it would truly address the issue.  Again, the dock and widgets could be set up as input and/or output Shiny objects, but I think these don't really fit into those categories.  It barely fits into the HTMLWidget specification as it's not *really* a JavaScript visualization library.  It lives there now for convenience sake.

Some other useful articles on Mutation Observers:
- [MutationObserver API](https://davidwalsh.name/mutationobserver-api) (David Walsh)
- [MDN web docs](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver)

Additional notes:
- If Mutation Observers get implemented, make sure you [disconnect](https://developer.mozilla.org/en-US/docs/Web/API/MutationObserver/disconnect) them.

# Widgets created in UI as input elements

Okay, fine, I remember seeing an example of Shiny elements that were hidden inputs.  This might be the way to go, in particular as certain events could be useful to capture from docks and widgets, such as addition or removal of widgets from a dock, or layout changes, etc.