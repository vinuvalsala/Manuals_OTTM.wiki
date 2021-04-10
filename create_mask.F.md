**create_mask.F**

This routine finds the mask file to run OTTM. The Mask file is created in the following manner.

>  if (uvel_read(i,k,j) .ne. 0.0) lmask(i,k,j) = 1.0

where uvel_read(i,k,j) is the u-velocity grids. lmask(i,k,j) is initialized as 0.0 in the initial.F file.

Further, it is reset to 1.0 for those values if u-velocity is non-zero.

OTTM is in a B-grid configuration. The tracer mask file tmask(i,k,j) is found as follows.
At first the u-velocity advection, and v-velocity advection at either size of the tracer grid cell faces
are calculated (both east-west and north-south). Then the vertical velocity convergence is calculated.
If convergence is non-zero the tracer mask is kept as 1.0 else 0.0.

> 
     adv_ve = (uvel_read(i,k,j)*lmask(i,k,j)
     &    + uvel_read(i,k,jm)*lmask(i,k,jm))
        adv_vw = (uvel_read(im,k,j)*lmask(im,k,j)
     &    +  uvel_read(im,k,jm)*lmask(im,k,jm))

        adv_vn = (vvel_read(i,k,j)*lmask(i,k,j)
     &  + vvel_read(im,k,j)*lmask(im,k,j))
        adv_vs = (vvel_read(im,k,jm)*lmask(im,k,jm)
     &  + vvel_read(i,k,jm)*lmask(i,k,jm))


        rx = ((adv_ve - adv_vw)*1) + ((adv_vn - adv_vs)*1)

        if (rx .ne. 0.0 ) tmask(i,k,j) = 1.0
        if (adv_ve .eq. 0.0 ) umask(i,k,j) = 0.0
        if (adv_vn .eq. 0.0 ) vmask(i,k,j) = 0.0
        bmask(i,k,j) = tmask(i,k,j)*umask(i,k,j)*vmask(i,k,j)
        if (tmask(i,k,j) .eq. 1.0) kmask(i,j) = k
        if (tmask(i,km,j) .eq. 1.0) kmask(i,j) = km
>


* tmask = Tracer grid mask file
* umask = U-velocity grid mask file
* vmask = V-velocity grid mask file
* bmask = Biology cell grid mask 
* kmask = 2-D mask