**boudary_layer_h.F**

This routine calculates the boundary layer height for calculating the mixing coefficients in the KPP routine.
The calculated 'bld' values are updated to 'mld(i,j)'. 

This routine is called in the 'sub_main.F.'

If this routine is not called, the 'mld(i,j)' values will be the same as those offline inputs.
