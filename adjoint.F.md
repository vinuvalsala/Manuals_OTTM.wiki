**adjoint.F**

This routine is for the adjoint data assimilation of surface ocean pCO2 observations. This does the following functions.
* run the forward model for the duration of assimilation window (1 or 2 months as per the set-up)
* sample the model output at observation locations
* run the adjoint model backward in time (the adjoint) and space by injecting the model-observation misfit and find its evolution
* finds the corrected initial condition and run the forward run as iteration
* repeat the forward-adjoint runs until solution converges 

This routine works only in the data assimilation mode. This is a specific routine and not used in regular OTTM tracer evolution cases.