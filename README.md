# **CRONUS-Earth v3 Python emulator and burial calculator**

A direct emulation of Balco et al. (2008)'s CRONUS-Earth online cosmogenic nuclide calculator (https://hess.ess.washington.edu/) in Python 
(user friendly Jupyter notebook form) and extension to calculate burial time.

The point of this is to extend the calculator to conduct simple paired-nuclide solutions for **burial-exposure scenarios** (assuming zero erosion),
**burial-erosion scenarios** (assuming production-decay-erosion steady state) or **age-erosion scenarios** (assuming zero burial). 

This follows Vermeesch (2007) but is mathematically updated to incorporate time-dependent production scaling schemes such as 'LSDn' (Lifton et al. 2014).
This requires downloading up to data pre-calcualted MATLAB lookup tables ('.mat' files) for the desired scaling scheme (available from CRONUS source code: 
https://hess.ess.washington.edu/math/v3/data).

This notebook also produces two-isotope plots ('banana plots') which are a direct Python emulation of IceTEA code from Jones et al (2019).

The notebook features markdown cells that guide you through the configuration and calculations. Using this notebook and its outputs should **appropriately credit 
Balco et al. (2008), Vermeesch (2007), and Jones et al. (2019)**. If calculating paired burial-exposure or burial-erosion results, please also accompanying 
paper **North et al. (in review)**. 

Built by Ryan North [rnorth.academic @ gmail . com] with assistance from Gemini 3.1 Pro and Claude Opus 4.8. 

# Requirements
Python packages:
> pip install numpy scipy matplotlib csv

Also, CRONUS v3 source data tables ('.mat' files) for time-dependent scaling schemes.


# References
Balco, G., Stone, J. O., Lifton, N. A., & Dunai, T. J. (2008). A complete and easily accessible means of calculating surface exposure ages or erosion rates from 10Be and 26Al measurements. Quaternary Geochronology, 3(3), 174–195. https://doi.org/10.1016/j.quageo.2007.12.001

Bierman, P. R., Marsella, K. A., Patterson, C., Thompson Davis, P., & Caffee, M. (1999). Mid-Pleistocene cosmogenic minimum-age limits for pre-Wisconsinan glacial surfaces in southwestern Minnesota and southern Baffin Island: a multiple nuclide approach. Geomorphology, 27, 25–39.

Jones, R. S., Small, D., Cahill, N., Bentley, M. J., & Whitehouse, P. L. (2019). iceTEA: Tools for plotting and analysing cosmogenic-nuclide surface-exposure data from former ice margins. Quaternary Geochronology, 51, 72–86. https://doi.org/10.1016/j.quageo.2019.01.001

Lifton, N., Sato, T., & Dunai, T. J. (2014). Scaling in situ cosmogenic nuclide production rates using analytical approximations to atmospheric cosmic-ray fluxes. Earth and Planetary Science Letters, 386, 149–160. https://doi.org/10.1016/j.epsl.2013.10.052

North, R.,  Rixon, R., Barrows, T.T., Wilcken, K., Di Nicola, L., Stuart, F., Le Brocq, A. and Fogwill, C. (2026), Long-term stability of ice sheet thickness around central Antarctic Peninsula nunataks. Communications Earth and Environment.

Vermeesch, P. (2007). CosmoCalc: An Excel add-in for cosmogenic nuclide calculations. Geochemistry, Geophysics, Geosystems, 8(8), 1–14. https://doi.org/10.1029/2006GC001530
