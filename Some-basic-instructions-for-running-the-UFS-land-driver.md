# ufs-land-driver: a simple land driver for the UFS land models

The model forcing and driver are separated in two repositories: **ufs_land_forcing** and **ufs_land_driver** respectively.

1) First clone these 3 repositories: 

`git clone https://github.com/barlage/ufs-land-driver.git`

`git clone https://github.com/NCAR/ccpp-physics.git`

2) Make sure your computer has a Fortran compiler and NetCDF software installed.

3) Navigate to driver

`cd ufs-land-driver`

4) Create a user_build_config file

`./configure`

5) Edit the user_build_config file to setup compiler, and library paths (to be consistent with your environment if not done by default). 

6) _Optional_ If the ufs-land-driver and ccpp-physics repositories were not cloned from the same directory, set the PHYSDIR to point to the top of the ccpp-physics directory.

7) Compile the code

`make`

All the modules from **ccpp-physics** should be compiled in **mod** directory, and all the drivers in **driver** directory, and the executable is in **run** directory.

## Example of single point test:

1) Clone the forcing data repository

`git clone https://github.com/barlage/ufs-land-forcing.git`

2) Edit the `user_build_config` for Fortran compiler and NetCDF library location

3) Compile the code

`cd single_point`

`make`

4) Create the forcing file (`ufs_land_forcing.19980101060000.nc`), static file (`ufs_land_driver_static.nc`), and initial conditions file (`ufs_land_driver_init.nc`)

`./create_point_data.exe`

5) Navigate the `ufs-land-driver/run` directory

6) There are 2 namelist files, one for noah and another for noah-mp model in `examples/single_point` directory. To modify and test them, copy one of them to the `run` directory (where the ufsLand.exe is) and update the “static_file”, init_file” and “forcing_dir” file directories to point to where the files created in 4. reside.

2) Run the executable by typing: `./ufsLand.exe`

***
