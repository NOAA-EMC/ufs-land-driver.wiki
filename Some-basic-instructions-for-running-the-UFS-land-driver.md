# ufs-land-driver: a simple land driver for the UFS land models

1) Clone the ufs-land-driver repository: 

`git clone --recurse-submodules https://github.com/barlage/ufs-land-driver.git`

2) Make sure your computer has a Fortran compiler and NetCDF software installed.

3) Navigate to driver

`cd ../ufs-land-driver`

4) Create a `user_build_config` file

`./configure`

5) Edit the `user_build_config` file to setup compiler, and library paths (to be consistent with your environment if not done by default). 

6) _Optional_ If you'd like to use a different `ccpp-physics` directory from the one automatically downloaded with the clone, set the `PHYSDIR` in `user_build_config` to point to the top of the `ccpp-physics` directory (path relative to the `mod` directory.

7) Compile the code

`make`

All the modules from **ccpp-physics** should be compiled in the `mod` directory, and all the drivers in the `driver` directory, and the executable is in the `run` directory.

# Pre 2021-12-06 (commit b3048d3a5) instructions

1) Clone the ufs-land-driver repository: 

`git clone https://github.com/barlage/ufs-land-driver.git`

2) Clone the ccpp-physics repository and checkout a known working commit:

`git clone https://github.com/NCAR/ccpp-physics.git`

`cd ccpp-physics`

`git checkout b127d9bbe9ea7`

3) Make sure your computer has a Fortran compiler and NetCDF software installed.

4) Navigate to driver

`cd ../ufs-land-driver`

5) Create a `user_build_config` file

`./configure`

6) Edit the `user_build_config` file to setup compiler, and library paths (to be consistent with your environment if not done by default). 

7) _Optional_ If the ufs-land-driver and ccpp-physics repositories were not cloned from the same directory, set the PHYSDIR to point to the top of the ccpp-physics directory.

8) Compile the code

`make`

All the modules from **ccpp-physics** should be compiled in the `mod` directory, and all the drivers in the `driver` directory, and the executable is in the `run` directory.

# Run a simple single point simulation

1) Navigate to the `ufs-land-driver/run` directory

2) There are 2 namelist files, one for noah and another for noah-mp model in `examples/single_point` directory. To modify and test them, copy one of them to the `run` directory (where the `ufsLand.exe` is) and update the `static_file`, `init_file` and `forcing_dir` file directories to point to where the files created with [single point forcing instructions](https://github.com/barlage/ufs-land-driver/wiki/Some-basic-instructions-for-running-the-UFS-land-driver) reside.

3) Run the executable by typing: `./ufsLand.exe`

***
