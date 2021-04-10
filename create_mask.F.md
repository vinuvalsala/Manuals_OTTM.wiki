**create_mask.F**

This routine finds the mask file to run OTTM. The Mask file is created in the following manner.

>  if (uvel_read(i,k,j) .ne. 0.0) lmask(i,k,j) = 1.0

where uvel_read(i,k,j) is the u-velocity grids. lmask(i,k,j) is initialized as 0.0 in the initial.F file.

Further, it is reset to 1.0 for those values if u-velocity is non-zero.

OTTM is in a B-grid configuration.