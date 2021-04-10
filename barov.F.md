**barov.F**

This routine calculates the barotropic flow component and its contribution to tracer transport.
This routine separates a barotropic (depth-averaged) flow field from the input currents and
calculates the advection velocities due to baroclinic and barotropic components separately.
Further, the barotropic velocity component is used to calculate the advection tendencies due to the
barotropic currents. If this routine is called, the normal advection tendencies will be
due to the pure baroclinic component.

This routine is not heavily tested and is not used usually.

**Dependencies:**

* grids.F

**Variables:**

* adv_feb = Advection flux due to barotropic velocity in the east phase of the grid
* adv_fwb = Advection flux due to barotropic velocity in the west phase of the grid
* adv_fnb = Advection flux due to barotropic velocity in the north phase of the grid
* adv_fsb = Advection flux due to barotropic velocity in the south phase of the grid
