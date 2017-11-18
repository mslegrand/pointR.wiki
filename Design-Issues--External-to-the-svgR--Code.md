== Specifications that Should be External to the svgR Source

=== Criteria for being External to svgR

==== Essential Features of the svgR source

- The svgR souce can be plopped into a knittr doc as is and rendered
- The svgR souce can be plopped into a shiny app as is  and rendered

We do not want to include into the svgR source anything which would require 
additional libraries or any specialized only for the sake of pointR. That is, any parameters/code which is only relevant to the ptR app should be kept desperate. A natural place for this would be inside a ptR project file.

== Examples of svgR=External Requirements

=== Editing values

- to edit an entry in the data.table that corresponds to a color, it would be great to pop-up a color picker dialog box.
- to edit an entry that has a numeric range choice, it would be great to pop-up a slider
- to edit an entry that specifies opacity, it would be great to have a slider (or clock)
- to edit an entry that has a fixed set of choices, a popup of choices.

The above requires knowing what each column represents. Now ptR could guess from the column name, (for example stroke probably should contain colors.), but an automated guess will often be wrong (how guess fill). So the user needs to be able to override that guess. But how?

- assign classes to the columns of the data.frame 
  - so either 
     - class(x$pts)='color' (and then do we need to define the 'color' class in knittr or shiny?)
     - or class(x$pts)<-c(class(x%pts),'color')
  - could get messy
- assigning the classes externally for only pointR to use.
  - how?
    - could use an popup on the column name in svgR source for the assigning process
    - could use an entirely different editor for assigning column types
  - either case resulting saved externally (in the  ptRproj file)
 

=== Filtering points

Another feature is to be able to filter points. By this I mean, the user can specify some
code dependent on  the selection name (and possibly more), which will take the value returned from the mouse click and transform it to something else (a custom snap to for example) prior to insertion into the ace editor.
This piece of code, is relevant only to pointR, and hence again should be external to the svgR source.

- how?
  - popup on selected point matrix/data.frame that provides an editor for that matrix/data.frame
  - a seperate window associated with the svgR file


