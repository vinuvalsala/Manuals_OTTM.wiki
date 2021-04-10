**advection.F**

This routine calculates the horizontal advection tendencies of tracer using mean and
bolus velocities.

Dependencies:
 * velocity.F
 * grids.F
 * shape_japan.F

Variables:

* adv_fe = advection velocity at the east face of the cell
* adv_fw = advection velocity at the west face of the cell
* adv_fn = advection velocity at the north face of the cell
* adv_fs = advection velocity at the south face of the cell
* adv_ft = advection velocity at top face of the cell
* adv_fb = advection velocity at the bottom face of the cell

* ADV_U = advection tendencies in the zonal direction
* ADV_V = advection tendencies in meridional direction
* ADV_W = advection tendencies in the vertical direction

* ADV_U_iso = advection tendencies in zonal direction due to bolus velocities
* ADV_V_iso = advection tendencies in meridional direction due to bolus velocities
* ADV_W_iso = advection tendencies in the vertical direction due to bolus velocities

Advection is calculated in 'flux form'. In the B-grid configuration, the adv_fe is the product of averaged tracer at the right and left side of the mid-way point of tracer grid multiplied with averaged zonal velocity from top and bottom of mid-way point of the velocity grid.









