**gent mcwilliams_tod.F**

This subroutine calculates the eddy-induced transport of tracer using the Gent and McWilliams (1994) parameterization.

Dependencies
* grids.F
* shape_japan

Variables

* adv_ve_iso: Bolus advection velocity in the east face of cell. 
* adv_vw_iso: Bolus advection velocity in the west face of cell.
* adv_vn_iso: Bolus advection velocity in the north face of cell.
* adv_vs_iso: Bolus advection velocity in the south face of cell.
* adv_vt_iso: Bolus advection velocity in the top face of cell.
* adv_vb_iso: Bolus advection velocity in the bottom face of cell.
* adv_fe_iso: Advection flux of tracer due to eddy induced bolus velocities at east face of cell.
* adv_fw_iso: Advection flux of tracer due to eddy induced bolus velocities at west face of cell.
* adv_fn_iso: Advection flux of tracer due to eddy induced bolus velocities at north face of cell.
* adv_fs_iso: Advection flux of tracer due to eddy induced bolus velocities at south face of cell.
* adv_ft_iso: Advection flux of tracer due to eddy induced bolus velocities at top face of cell.
* adv_fb_iso: Advection flux of tracer due to eddy induced bolus velocities at bottom face of cell.

