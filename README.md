# MCPAK

This is a package for Monte Carlo sampling of single polymer chains. Three different chain
architectures are supported:

- Linear
- Ring
- Graft (linear or ring). Examples include bottlebrushes and comb polymers.

Initial topologies can be generated using the python scripts in *utils/models*.

## Compilation

The code can be compiled using the Makefile in the *build* directory with a 2008
standard compliant fortran compiler (checked with *gfortran >= 7.0* ). There is
a dependency on the Intel Math Kernel Library. The variables *MKLROOT* and *MKL_INTRFC* 
may be changed to reflect the actual paths on the system to be installed. 

## Running the code

After successful compilation, an executable named *mcpak* will be created in the
*bin* directory. This executable reads in all input from a file called
*control.txt* (see *test/mcpak/control.txt* for an example). The code supports
the following kinds of MC moves:

- Displacement
- Crankshaft
- Pivot
- Side chain pivot (for grafted polymers)
- Restricted pivot (for grafted polymers). Unlike usual pivot, the rotation axis
  for is chosen along the bond incident to the pivot point. This move may be useful 
  for molecules that are restricted to be in a stretched conformation or if angular 
  constraints need to be respected. 

Output trajectory files are in binary format, which can be converted to ascii
using the code *traj2txt* in *utils/traj2txt*. 
