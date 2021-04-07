**Chapter-1**

Ocean Tracer Transport Model (OTTM) is developed within the satellite research group of [GOSAT](http://www.gosat.nies.go.jp/en/). It was developed with a purpose of generating sea-to-air CO2 flux priors of the global oceans for the satellite inversion of GOSAT atmospherics CO2 data. 

**Background**

At the time of starting [GOSAT](http://www.gosat.nies.go.jp/en/) project at NIES, Tsukuba, Japan there was a core team working on atmospheric greenhouse gas inverse modelling. The fundamental tool of the research group was the Global Atmospheric Tracer Transport Model known as [NIES-TM](https://acp.copernicus.org/articles/13/1713/2013/). During the initial stages of GOSAT inverse modelling research, three components of prior-fluxes were identified to be developed. (1) Terrestrial carbon fluxes, (2) fossil fuel inventories and (3) sea-to-air co2 fluxes. OTTM is developed as part of generating sea-to-air CO2 prior fluxes in the GOSAT research group.

NIES-TM has fuelled the idea of developing a tracer transport model for the ocean. Unlike atmospheric transport models, the ocean  tracer transport models are not popularly used in the ocean community due to its limited applications. Conventionally the offline components of tracer modules derived from online models (OGCMs) were used for specific purposes ([Sen Gupta et al., 2004](https://journals.ametsoc.org/view/journals/phoc/34/12/jpo2651.1.xml), [Fukumori et al., 2004](https://journals.ametsoc.org/view/journals/phoc/34/3/2515.1.xml)). However, a generic and exclusive ocean tracer transport model was not existing at that time. Morever ocean re-analysis data became popular in the middle of 2000s and that offered a unique opportunity of application of an 'Ocean Tracer Transport Model' which can utilise any ocean re-analysis input and find transport of meaningful tracers in the ocean. This is the basic idea behind development of OTTM.

**Initial thoughts**

OTTM was born by the discussions with GOSAT model group lead Dr. Shamil Maksyutov at NIES, Tsukuba, Japan in 2006. The plan was made as follows. At first identify potential sources of re-analysis data which can be utilised to run an ocean tracer transport model. A few ocean re-analysis data available that time was [SODA](https://climatedataguide.ucar.edu/climate-data/soda-simple-ocean-data-assimilation). The data available were mostly the 3-dimensional ocean currents, temperature, salinity, surface momentum and heat fluxes. There was no sub-grid scale parameters such as mixing coefficients or bolus velocity transports. Therefore, it was decided as follows.
* The model should be compatible for a wide range of re-analysis inputs
* The model should diagnosis the sub-grid scale processes such as vertical mixing, bolus velocities, isopycnal mixing etc. with the given input of standard variables usually available with a re-analysis data product
* The model should be computationally efficient

**Design**

The code is generated in Fortran-77 with parallel processing capabilities. The equation of tracer evolution has essential components as follows.
* Advection in horizontal and vertical direction 
* Diapycnal diffusion 
* Isopycnal diffusion
* Isopycnal advection of tracer due to meso-scales
* Surface vertical mixing based on KPP scheme

The grids have following features.
* B-grid structure
* Polar grids with FFT filtering for high wave numbers in the Artic region
* Z-level vertical grids
* Partial cell for bottom boundary to adjust mass conservation
![Grids](https://www.valsala-orl.net/Files/Image/OTTM.gif)

(**Figure-1**: Ideal Tracer evolution in a sphere rotation case. Surface velocities are assumed as surface speed of a sphere rotation with respect to an axis. The velocities are non-convergent in this case. The ideal tracer of a Gaussian shape is initialised and allowed to evolve with the 'sphere rotation' currents.)

A design and validation of OTTM can be found here ([Valsala et al., 2018](https://journals.ametsoc.org/doi/full/10.1175/2007JCLI2018.1))