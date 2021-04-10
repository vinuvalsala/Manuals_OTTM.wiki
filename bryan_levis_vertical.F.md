**bryan_levis_vertical.F**

This routine calculates background vertical diffusion coefficients' profile based on the Bryan and Lewis (1979) paper. 

* afkph = 0.8
* dfkph = 1.05
* sfkph = 4.5e-5
* zfkph = 2500.0e2
* rcm2tom2 = 1.0e-4

With the above-fixed coefficients, the routine produces mixing vertical mixing coefficients for the entire water column. Further, this is appended to the tr_mix_coeff(k).