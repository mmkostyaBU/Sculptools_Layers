# Changelog

All notable changes to **Sculptools: Layers** are listed here, newest first.

## 1.1.1

### Changed

- **Faster layer actions on Multires.** Toggling a layer's visibility, Add
  Layer, Merge Down, Duplicate Layer, Invert Layer and Mirror Layer save your
  strokes and do their work in one step instead of two. On a Multires object
  the eye and most of these buttons respond about 30% faster, and Add Layer
  about twice as fast. Results and Ctrl+Z are unchanged.

## 1.1.0

### Added

- **Clear Layers.** After a remesh, a retopology or any other change to the
  mesh topology, the layers no longer fit the mesh and the panel shows the red
  *Layer data unusable* box. That box now has a **Clear Layers** button: it
  discards the layer data of the object, after a confirmation, so you can
  start new layers on the new topology. The mesh keeps its current shape. To
  keep the layers instead, cancel and undo the topology change.

### Changed

- **One alert after a topology change, not two.** The panel used to show the
  *Layer data out of sync* box together with *Layer data unusable* for the same
  cause. Only the second one is shown now.
- The extension is listed under the *Sculpt* and *Mesh* tags only.
- Tooltips of Add Layer, Remove Layer, Collapse All, SubD, UnSubD and
  Duplicate Data now say what the button does. The Duplicate Data button is
  also called *Duplicate Data* in the F3 search and in the undo history.

### Fixed

- **Applying the Multires modifier** no longer blocks layers that still fit
  the mesh: they keep working on the applied mesh.
- **Link Data** refuses layer data made for a different Multires mesh, with a
  message, instead of failing with an error. If a link fails anyway, the
  previous layer data is put back.
- **Bake to Shape Keys from a Shift+D copy** builds the copy's own result
  object and no longer rewrites the original's.
- **A layer or a pose named "Basis"** no longer overwrites the Basis shape key
  of the bake result.
- **Very long layer names, and an empty pose name,** no longer add a shape key
  on every re-bake.
- **Deleting the Morph Brush copy by hand** now gives the Layer brush its
  settings back and shows the object again.
- **Clean Up Unused Data** can now be undone with Ctrl+Z without losing the
  strokes made before it.
- **Other selected objects stay selected** when a layer action rebuilds a
  Multires object.
- **An object with two Multires modifiers** works: the top one is used
  everywhere.
- **An object brought in with File > Append** no longer shows its layer data
  as a second mesh: the first layer action puts the data back where it
  belongs, and the Data menu and Clean Up see it.
- The first layer of a mesh with shape keys is built from the Basis key, so a
  save with no stroke no longer stores a difference.

## 1.0.0

The first release.
