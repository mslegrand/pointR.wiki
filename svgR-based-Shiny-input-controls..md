# Easy generation of svgR based Shiny input controls.

Add pointR project type for creating svgR shiny input controls. This is essentially a template consisting
of 
1. An R file that contains the svgR and ptR list (which can be edited and viewed as usual)
2. An R file for the UI portion (sourcing the above ptR file) and a R file for the updates
3. A javascript file for the handling of the js portion.
4. A test file to test the final component.

The goal is a turn key generator that would require minimal to none javascript coding on the user's part.  I thought this would be not too difficult, but an issue has arisen in the testing the control. Ideally one would launch a shiny app to test, **but runApp cannot be called inside a shinyApp**.

As a  work around this we might

1. launch a the test by shell script. (Ok for linux. mac, but not windows)
2. Use some variation of modules?
3. Use insertUI / removeUI in a judicious fashion. 

The test needs to indicate the new value when changed and also allow the user to trigger any updates.



