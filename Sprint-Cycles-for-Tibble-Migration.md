* Upon tag replace ptR matrix by ptR list of matrices with each matrix being a tagged group
  * Minimal change to interface. Continue to use the tag field inside the tagR array.
  * change point formatter to use list when tags exist.
  * add row entry to point entry when tag exists
  * add row entry to selected point
* Remove tag from tagR array
  * all modules will need to be edited
  * javascript to be edited
* combine ptR and tagR into a single list (say ptR)
  * add ptCol to selected Point
  * add ptCol to modulePoints gui, and 
  * repace tag index by row index
  * again rewrite formators
  * again rewrite ptR template
* Remove ptR and replace with user select
  * again rewrite formators
  * again rewrite ptR template
  * add edit for column types

   