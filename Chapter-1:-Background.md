**Chapter-1**

Ocean Tracer Transport Model (OTTM) is developed within the satellite research group of [GOSAT](http://www.gosat.nies.go.jp/en/). It was developed to generate sea-to-air CO2 flux priors of the global oceans for the satellite inversion of GOSAT atmospherics CO2 data. 

**Background**

At the time of starting [GOSAT](http://www.gosat.nies.go.jp/en/) project at NIES, Tsukuba, Japan, a core team was working on atmospheric greenhouse gas inverse modeling. The research group's fundamental tool was the Global Atmospheric Tracer Transport Model known as [NIES-TM](https://acp.copernicus.org/articles/13/1713/2013/). During the initial stages of GOSAT inverse modeling research, three components of prior-fluxes were identified to be developed. (1) Terrestrial carbon fluxes, (2) fossil fuel inventories, and (3) sea-to-air co2 fluxes. OTTM is developed as part of generating sea-to-air CO2 prior fluxes in the GOSAT research group.

NIES-TM has fuelled the idea of developing a tracer transport model for the ocean. Unlike atmospheric transport models, the ocean tracer transport models are not popularly used in the ocean community due to their limited applications. Conventionally the offline components of tracer modules derived from online models (OGCMs) were used for specific purposes ([Sen Gupta et al., 2004](https://journals.ametsoc.org/view/journals/phoc/34/12/jpo2651.1.xml), [Fukumori et al., 2004](https://journals.ametsoc.org/view/journals/phoc/34/3/2515.1.xml)). However, a generic and exclusive ocean tracer transport model did not exist at that time. Moreover, ocean re-analysis data became popular in the middle of the 2000s. That offered a unique opportunity to apply an 'Ocean Tracer Transport Model' that can utilize ocean re-analysis input and find transport of meaningful tracers in the ocean. This is the basic idea behind the development of OTTM.

**Initial thoughts**

OTTM was born by the discussions with GOSAT model group lead Dr. Shamil Maksyutov at NIES, Tsukuba, Japan, in 2006. The plan was made as follows. At first, identify potential re-analysis data sources that can be utilized to run an ocean tracer transport model. A few ocean re-analysis data are available at that time, such as [SODA](https://climatedataguide.ucar.edu/climate-data/soda-simple-ocean-data-assimilation). The data available were mostly the 3-dimensional ocean currents, temperature, salinity, surface momentum, and heat fluxes. There were no sub-grid scale parameters such as mixing coefficients or bolus velocity transports. Therefore, it was decided as follows.
* The model should be compatible with a wide range of re-analysis inputs
* The model should diagnosis the sub-grid scale processes such as vertical mixing, bolus velocities, isopycnal mixing, etc. with the given input of standard variables usually available with a re-analysis data product
* The model should be computationally efficient

**Design**

The code is generated in Fortran-77 with parallel processing capabilities. The equation of tracer evolution has essential components as follows.
* Advection in the horizontal and vertical direction 
* Diapycnal diffusion 
* Isopycnal diffusion
* Isopycnal advection of tracer due to mesoscale
* Surface vertical mixing based on KPP scheme

The grids have the following features.
* B-grid structure
* Polar grids with FFT filtering for high wavenumbers in the Arctic region
* Z-level vertical grids
* Partial cell for a bottom boundary to adjust mass conservation
![Grids](https://www.valsala-orl.net/Files/Image/OTTM.gif)

(**Figure-1**: Ideal Tracer evolution in a sphere rotation case. Surface velocities are assumed as the surface speed of a sphere rotation concerning an axis. The velocities are non-convergent in this case. The ideal tracer of a Gaussian shape is initialized and allowed to evolve with the 'sphere rotation' currents.)

A design and validation of OTTM can be found here ([Valsala et al., 2018](https://journals.ametsoc.org/doi/full/10.1175/2007JCLI2018.1))