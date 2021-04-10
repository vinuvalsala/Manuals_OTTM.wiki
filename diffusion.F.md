**diffusion.F**

This routine calculates the Laplacian horizontal diffusion of the tracer. 

**Dependencies:**
* grids.F
* shape_japan.F

**variables:**
* dif_fe = diffusion flux at east face of the tracer grid 
* dif_fw = diffusion flux at west face of the tracer grid
* dif_fn = diffusion flux at the north face of the tracer grid
* dif_fs = diffusion flux at the south face of the tracer grid
* dif_ft = diffusion flux at the top face of the tracer grid
* dif_fb = diffusion flux at the bottom face of the tracer grid
* DIFF_U = diffusion flux tendencies in zonal direction
* DIFF_V = diffusion flux tendencies in meridional direction
* DIFF_W = diffusion flux tendencies in vertical direction
* Am(j) = latitude dependent Laplacian diffusion coefficient calculated in the routine polar.F
* rAI = coefficient for isopycnal mixing calculated using flow velocity due to bolus velocities calculated in gm_isopycnal_mix.F

If the isopycnal mixing is enabled the DIFF_U, _V, _W variables are added with tendencies of diffusion due to isopycnal mixing components too.


