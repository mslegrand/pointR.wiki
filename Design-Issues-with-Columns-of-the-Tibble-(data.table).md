== The Need for a Project File

=== Editing values

- to edit an entry in the data.table that corresponds to a color, it would be great to pop-up a color picker dialog box.
- to edit an entry that has a numeric range choice, it would be great to pop-up a slider
- to edit an entry that specifies opacity, it would be great to have a slider (or clock)
- to edit an entry that has a fixed set of choices, a popup of choices.

The above requires knowing what each column represents. Now pointR could guess from the column name, (for example stroke probably should contain colors.), automatic guess will often be wrong (how guess fill). So the user needs
to be able to override that guess. This means we need a config specifing  the intended meaning of each column. This config is pointR specific, so if we want to export to knitR or elsewhere, it's a bad idea to include the config specifier in the R source used to be used to generate the final image. Since we need to save and load, that config should be saved to another file,
which means that to customize we need the notion of a pointR-project file. 

=== Filtering points

Another feature is to be able to filter points. By this I mean, the user can specify some
code dependent on  the selection name (and possibly more), which will take the value returned from the mouse click and transform it to something else (a custom snap to for example) prior to insertion into the ace editor.
This piece of code, is relevant only to pointR, and hence again should be separate from the R source. Again this points to the need of a pointR-project file.



== Currently we have a menu on the rhs consisting of 4 entries 

* points adds/delete/move individual points)
* tags 
  * drag  clone/delete/move sets of points
  * value select set of points and edit the column values of the row corresponding to those points
* transform
  * rotate, scale, translate an graphical object
* console
  * error output 
  * r output

=== Editing values

- replace drop down *name* selector with a navigator bar at the top (bar may slide if necessary)
- replace drop down *column* selector with a navigator bar just below the name selector (bar may slide if necessary)
- replace *row* selector with with a navigator bar at the bottom 


