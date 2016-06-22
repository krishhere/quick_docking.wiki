A FORTRAN code for simple protein-protein docking. The code needs two PDB input files and uses the Fobonacci-grid golden ratio approach to generate the poses.

For compilation use BLAS libraries with required compiler:

eg: ifort -o  quick_docking  quick_docking.f90 -llapack -lblas

###QUICK DOCKING - Version 1.0 (10/1/2013)

###USAGE: ./quick_docking pdb1 pdb2 [n] [rotations] [min_distance]

pdb1 - PDB file of molecule A

pdb2 - PDB file of molecule B

n - (optional) odd integer (Default 25) independent rotations for A,B (even integer might also work)

rotations - (optional) integer (Default: 5) number of relative rotations between A,B

min_distance - (optional) float (Default: 4.0 Ang) minimum distance between A,B

NOTES: 

A total of n*n*rotations starting conformations will be generated.

Output wil be stored as from 1.pdb to XXX.pdb in the current folder.

For all-atom docking, 0.0 < min_distance < 2.0 is recommended.

