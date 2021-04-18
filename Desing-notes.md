# Design notes

### Difference between gmsh/core and packages/+mp/+gmsh

The main difference is that gmesh/core implements data structure based on ordinary matrices and cell arrays.
The mp package and its subpackags use data structure based on classes - most notably on shared arrays.