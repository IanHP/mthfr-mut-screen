
# a02-create_md
the general files requires to run NAMD simulation, and scripts to help setup pdb/psf

## File Description
- restart_files: allows restarting the MD simulation if it crashes.
- start_files: allows starting the MD simulation.
- [CellBasisVecCalc.tcl](/a02_create_md/CellBasisVecCalc.tcl): calculates the dimensions for the periodic boundry condition.
- [constraint.tcl](/a02_create_md/constraint.tcl): takes in PDB and PSF and constrains protein fully.
- [fix.tcl](/a02_create_md/fix.tcl): takes in PDB and PSF and constrains protein fully.
- [solvate_system.tcl](/a02_create_md/solvate_system.tcl): takes in PDB and PSF and solvates it.
