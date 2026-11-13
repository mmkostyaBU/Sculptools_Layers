# Changelog

All notable changes to **Sculptools: Layers** are listed here, newest first.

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

## 1.0.0

The first release.
