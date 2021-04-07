## Example to creating forcing for single point test using provided Bondville data:

1) Clone the forcing data repository

`git clone https://github.com/barlage/ufs-land-forcing.git`

2) Enter into forcing repository:

`cd ufs-land-forcing`

3) Edit the `user_build_config` for Fortran compiler and NetCDF library location

4) Compile the code

`cd single_point`

`make`

5) Create the forcing file (`ufs_land_forcing.19980101060000.nc`), static file (`ufs_land_driver_static.nc`), and initial conditions file (`ufs_land_driver_init.nc`)

`./create_point_data.exe`

## Create your own single point forcing

1) Edit `bondville.forcing` in `single_point/`

2) Re-run `create_point_data.exe`
