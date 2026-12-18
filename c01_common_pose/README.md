
# c01_common_pose
scripts to find of common poses, then analysis of present interactions (comes from discovery studio output)

## File Description
- [dcd_loading.m](/c01_common_pose/dcd_loading.m): MATLAB script that loads in a trajectory.
- [pca_plot_sep.m](/c01_common_pose/pca_plot_sep.m): takes in loaded trajectory and creates PCA plot. Each frame is a dot.
- [create_pose_dcd.tcl](/c01_common_pose/create_pose_dcd.tcl): creates a trajectory file of all frames in a common conformation.
- [pose_analysis.ipynb](/c01_common_pose/pose_analysis.ipynb): notebook that takes 5 random frames of a common conformation. These should be input into discovery studio. Then using interaction data from discovery studio, will create a table of all present interactions for each frame / conformation.
