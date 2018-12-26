

1. The earliest version of pointR simply rendered points, and allowed them to be referenced as needed
2. Transforms are added, to allow repositioning of objects. The downside is that this was done using
3. The *transform=matrix*, which does not support animation.
4. Tagging is introduced via tagR. Tagging of points presented a way break a matrix of points up intopieces and iterate through those pieces
5. Implemented adding values to the data.frames in tagR. This allowed for assigning attributes to sets of tagged points. Of course, not just attributes are possible. For example, each tagged set might be assigned a shape to be implement during the iteration through the tagged matrix.
6. Implemented implemented  translating of a set of points defined by a tagged index.
7. Implemented cloning of a set of points defined by a tag index. 
8. Implemented the deletion of a set of points defined by a tag index
9. Implemented reshuffling the order of the tagged points. One use of this is to change the z-order of the presentation.
10. Add some fileio (using svDialogs) and editor options.
11. Refactored to use shiny modules
12. Added warning and error messages to the ace editor. This was done using a custom peg parser in javascript.
13. Added user snippets input loading. (sans any snippet editor)
14. Added custom completions of svgR code. (requires parser)
15. Added custom undo-manager. (Required to enable undos past last commit.)
16. Refactor virtually everything so that instead of the source being maintained on the server, it is maintainded by ace (consistent with the custom undo manager)
17. Added support for running/rendering
  a. svgR files without any ptR definitions. 
  b. r plain R files
18. - previously pointR only accepted svgR files with a list of point definitions (ptR)
19. Replaced svDialogs with shinyFiles.
20. Added multi-tab windows
21. Added projects (pprj)
22. Make projects relocatable

