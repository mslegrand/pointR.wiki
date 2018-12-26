
## An Intuitive Approach to adding animation

Not clear how to do this, but it needs to be visually clear. Some ideas are:

- A from-to motion defined using the mouse
- Mouse click to set attribute at a given time.
- A sliding bar to indicates time 


## Replace the current use of Transform Matrix with a list

Currently we use the transform matrix for translation, rotating, scaling.
The downside to this is

- AnimateTransform does not support matrices (as far as I know)
- Not easy to break apart ( example we might want to translate objects A, B, C by the same amount, but rotate only B). 
- Not easy to understand or edit sensibly

An alternative approach would be to create a named tfRm list similar to the ptR and tagR lists, and record
sequences of rotate, translate, scale.  Then have each figure reference a named tfRm list.
