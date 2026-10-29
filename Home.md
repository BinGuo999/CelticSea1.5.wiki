Documentation for the Celtic Sea NEMO model configuration.

Overview: 
The guide is set up for Cirrus HPC system (https://www.cirrus.ac.uk/), which is mostly identical to the process on already-ended Archer2 HPC. If you are using a different HPC system, you might need to make relavent adoption for your compilation and model running. And please note that same model configuration may have slightly different model output because of floating-point arithmetic, Compilers and MPI process, etc.
In here, we aim to provide both automatic deploy script and brief explanation after the configuration. 


Introduction of CS1.5 NEMO model
To downscale future climate projections in the coastal ocean, we are developing a regional NEMO–ERSEM configuration for the Celtic Sea, capable of long-term ocean–biogeochemical simulations. This is a sub-regional small-domain model with less vertical layers (30), so it's computational-efficiency to run, previous physical nemo running results showing it cost roughly and 25mins wall-time using 4 nodes on Cirrus to finish 1-years full-forced model simulation.

Key features of Celtic sea NEMO-ERSEM model:
Directly cut-out from AMM15 domain
Downscaled forcing from AMM7 reanalysis
Less vertical layers (30)
Wetting & Drying feature

![Celtic Sea model domain](https://github.com/BinGuo999/CelticSea1.5/blob/4f0d375d26dd563450eb6cb01f90b22ecb96235f/CS_cutout_GEG_SF12_grid.png)