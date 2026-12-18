
# mthfr-mut-screen
Scripts to  create MD simulation of mutated MTHFR and find key statistics from each simulations.

# Subsections
0 = archives / templates. Not involved in actual pipeline.
a = deciding which mutations and creating MD simulations.
b = simple MD simulation analysis. RMSF, RMSD, H-bond distance, ligand distance
c = more complex MD simulation analysis. Common frame interactions, free energy calc.


Common_pose: allows determination of common poses, then analysis of present interactions (comes from discovery studio output)
Create_MD: the general files requires to run NAMD simulation, and scripts to help setup pdb/psf
HBond_analysis: allows finding all H-bond across trajectories
ligand_pocket_distance: allows finding distance between pocket and ligand
MD_analysis_prep: scripts that help with setting up MD outputs for analysis
Prodigy: allows running of prodigy-lig and analysis, which predicts deltaG of ligand-protein interaction

distance_hbond: allows finding distance between two atoms and strength of H-bonds
rmsx: allows finding RMSD and RMSF of trajectory
