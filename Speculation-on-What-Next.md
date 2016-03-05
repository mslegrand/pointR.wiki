## A Better Layout.

* Need to be able to expand either panel to full screen when desired.
* What about multiple scripts (editors?) and plots (and outputs) simultaneously?, 

## Add attribute-value selector/chooser anologous to ptR

- A user editable list, with attrib names and corres vector of values (similar to ptR)
  something like
 
     attrs=list(
               fill=c('red', 'green','blue'), 
               stroke=c('red', 'green','blue'), 
               stroke.width=c(1,5,10,20)
     )

- only items of the given predetermined class would be selectable
- a selected item would be set via mouse click and a selection of the value in the attr list

## Add Drag and Drop Compounds

- add selection bar consisting of compounds (icons would be just scaled svg)
- items in selection could be loaded or user defined on the fly.
- items would be dropped into plotting area
- after dropping, code in editor would be update to include the new calls to the compounds dropped

This could provide a flexible and potentially unlimited approach to extensions.
Recall a compound is a composition of elements wrapped in a function and can be used exactly like an element.
Custom charting widgets might fall under this umbrella

## Add Editor Short Cuts
* for shapes? (circles, ellipses, ...)
* for animations?
* for grouping/ungouping?
