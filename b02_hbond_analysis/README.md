
# b02_hbond_analysis
scripts to find all H-bond across trajectories, then find distances of key ones

## File Description
- [h-bond.tcl](/b02_hbond_analysis/h-bond.tcl): VMD script that finds all H-bonds between cofactor and protein.
- [VMD_hbond_extract.ipynb](/b02_hbond_analysis/VMD_hbond_extract.ipynb): for each H-bond, finds % of frames with it. Then creates input for next script.
- [distance_hbond.ipynb](/b02_hbond_analysis/distance_hbond.ipynb): for input H-bond, calculates distance between acceptor and donor for each frame.
