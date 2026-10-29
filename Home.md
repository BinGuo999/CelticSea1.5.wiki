Documentation for the Celtic Sea NEMO model configuration.


**Overview**


This guide is designed for the Cirrus HPC system (https://www.cirrus.ac.uk/), and the setup procedure is largely the same as that previously used on ARCHER2. 
If you are using a different HPC system, you may need to adapt the compilation and execution procedures. Note that the same model configuration may produce slightly different outputs on different systems owing to differences in floating-point calculations, compilers, MPI libraries and process counts.
Here, we provide an automated deployment script alongside a brief explanation of each configuration step.


**Introduction of CS1.5 NEMO model**


To downscale future climate projections in the coastal ocean, we are developing a regional NEMO–ERSEM configuration for the Celtic Sea, capable of long-term ocean–biogeochemical simulations. The model is computationally efficient, requiring approximately 1 hour and 40 mins of wall-clock time on 4 Cirrus nodes to complete 1-year of full-forced simulation.


**Key features of Celtic sea NEMO-ERSEM model:**


Directly cut-out from AMM15 domain
Downscaled forcing from AMM7 reanalysis
Less vertical layers (30)
Wetting & Drying feature

![Celtic Sea model domain](https://github.com/BinGuo999/CelticSea1.5/blob/4f0d375d26dd563450eb6cb01f90b22ecb96235f/CS_cutout_GEG_SF12_grid.png)