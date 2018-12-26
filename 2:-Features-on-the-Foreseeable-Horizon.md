## Add a Generator for generation svgR based Shiny input controls.


Write a turn key input control generator based on the svgR that would require minimal to none javascript coding on the user's part.  I thought this would be not too difficult, but an issue has arisen in the testing the control. Ideally one would launch a shiny app to test, **but runApp cannot be called inside a shinyApp**.

To work around this we might

1. launch a the test by shell script. (Ok for linux. mac, but not windows)
2. Use some variation of modules?
3. Use insertUI / removeUI in a judicious fashion. 

The test needs to indicate the new value when changed and also allow the user to tigger an update.

## Step through source while rendering.

Allow the user to step through the code, to observe the sequence of rendering events as they occur.
Of course, since to render, one return from the svgR call, this is not simple a debug or browser call, To implement this one needs to remove the remaining portions of the R call or the remaing portions of the SVG tree
and then execute. 


