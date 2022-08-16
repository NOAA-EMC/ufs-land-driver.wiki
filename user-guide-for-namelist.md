# Description of namelist
## Name list file includes 6 sections: 
### 1. run_setup
### 2. land_model_option
### 3. structure
### 4. soil_setup
### 5. noahmp_options
### 6. forcing
Below are the options for each section, if we do not add that option on the namelist the default value will apply
## run_setup:
* **static_file**: path to the static file directory (is required)
* **init_file**: path to the initial condition file directory (is required)
* **forcing_dir**: path to the forcing directory (is required)
* **output_dir**: path to the directory that the output files will save
* **timestep_seconds**: time step of model output in seconds
* **simulation_start**: [yyyy-mm-dd hh:mm:ss] can use this to run the driver using initial file or run the driver using restart_simulation
* **simulation_end**: simulation end date [yyyy-mm-dd hh:mm:ss] (we can use this or number of run_days)
* **run_days**: number of days to run. if we can use simulation_end, or we can specify the number of days/hours/minutues/seconds for model run
* **run_hours**: number of hours to run
* **run_minutes**: number of minutes to run
* **run_seconds**: number of seconds to run
* **run_timesteps**: number of timesteps to run
* **separate_output**: set to ".true." is want to save the output files, if not se to ".false." (is required)
* **location_start**: the location of the vector to start (can be total vector or part of the vector)
* **location_end**: the location of the vector to end (should be greater than or equal to location start)
* **restart_dir**: path to the directory that restart files will save
* **restart_frequency_s**: Restart frequency in seconds, write the restart file 
* **restart_simulation**: set to ".true." if want to do restart simulation, if not set to ".false."(this is another option to run the driver)
* **restart_date**: date of the initial restart file for restart simulation
## land_model_option:
* **land_model**: choose land model: 1=noah, 2=noahmp (is required)
## structure:
* **num_soil_levels**: number of soil levels
* **forcing_height**: forcing height [m]
## soil_setup: 
* **soil_level_thickness**: soil level thicknesses [m]
* **soil_level_nodes**: soil level centroids from surface [m]
## noahmp_options:
* **dynamic_vegetation_option** : options for dynamic vegetation: 
1. off (use table lai; use fveg = shdfac from input)
2. on  (together with opt_crs = 1)
3. off (use table lai; calculate fveg)
4. off (use table lai; use maximum vegetation fraction)
5. on  (use maximum vegetation fraction)
6. on  (use FVEG = SHDFAC from input)
7. off (use input LAI; use FVEG = SHDFAC from input)
8. off (use input LAI; calculate FVEG)
9. off (use input LAI; use maximum vegetation fraction)
10. crop model on (use maximum vegetation fraction)

* **canopy_stomatal_resistance_option**:options for canopy stomatal resistance
1. ball-berry
2. jarvis 

* **soil_wetness_option**: options for soil moisture factor for stomatal resistance:
1. noah (soil moisture)
2. clm  (matric potential)
3. ssib (matric potential)

* **runoff_option**: options for runoff and groundwater:
1. topmodel with groundwater (niu et al. 2007 jgr)
2. topmodel with an equilibrium water table (niu et al. 2005 jgr)
3. original surface and subsurface runoff (free drainage)
4. bats surface and subsurface runoff (free drainage)
5. miguez-macho&fan groundwater scheme (miguez-macho et al. 2007 jgr; fan et al. 2007 jgr)

* **surface_exchange_option**: options for surface layer drag coeff (ch & cm):
1. m-o
2. original noah (chen97)
3. myj consistent; 4->ysu consistent. mb: removed in v3.7 for further testing

* **supercooled_soilwater_option**: options for supercooled liquid water (or ice fraction):
1. no iteration (niu and yang, 2006 jhm)
2. koren's iteration

* **frozen_soil_adjust_option**: options for frozen soil permeability:
1. linear effects, more permeable (niu and yang, 2006, jhm)
2. nonlinear effects, less permeable (old)

* **radiative_transfer_option**: options for radiation transfer:
1. modified two-stream (gap = f(solar angle, 3d structure ...)<1-fveg)
2. two-stream applied to grid-cell (gap = 0)
3. two-stream applied to vegetated fraction (gap=1-fveg)

* **snow_albedo_option**:options for ground snow surface albedo:
1. bats
2. class

* **precip_partition_option**: options for partitioning  precipitation into rainfall & snowfall:
1. jordan (1991)
2. bats: when sfctmp<tfrz+2.2
3. sfctmp < tfrz
4. use wrf microphysics output

* **soil_temp_lower_bdy_option** : options for lower boundary condition of soil temperature:
1. zero heat flux from bottom (zbot and tbot not used)
2. tbot at zbot (8m) read from a file (original noah)

* **soil_temp_time_scheme_option**: options for snow/soil temperature time scheme (only layer 1):
1. semi-implicit; flux top boundary condition
2. full implicit (original noah); temperature top boundary condition
3. same as 1, but fsno for ts calculation (generally improves snow; v3.7)

* **thermal_roughness_scheme_option**: options for thermal roughness scheme
1. z0h=z0 
2. czil 
3. ec style
4. kb inversed

* **surface_evap_resistance_option** : options for surface resistent to evaporation/sublimation:
1. sakaguchi and zeng, 2009 (defualt)
2. sellers (1992)
3. adjusted sellers to decrease rsurf for wet soil
4. option 1 for non-snow; rsurf = rsurf_snow for snow (set in mptable); ad v3.8
* **glacier_option**: option for glacier treatment

## forcing:
* **forcing_timestep_seconds**: timestep [s] between forcing file

* **forcing_regrid**: forcing regrid options: 
> * esmf: regrid
> * none: no regrid

* **forcing_regrid_weights_filename**: path to the forcing regrid weight file

* **forcing_type**: Different forcing types:
> * single_point (assumes all the time are in one file)
> * mm_3h (assumes three-hourly stored in monthly file)
> * mm_1h (assumes hourly stored in monthly file)
> * dd_1h (assumes hourly stored in daily file)

* **forcing_filename**: name of forcing file
         
* **forcing_interp_solar** : zenith or linear

* **forcing_time_solar** : period_average or instantaneous

* **forcing_name_precipitation**: forcing precipitation [mm/s]
     
* **forcing_name_temperature**: forcing air temperature [K]

* **forcing_name_specific_humidity**: forcing specific humidity [kg/kg]

* **forcing_name_wind_speed**:forcing wind speed [m/s]

* **forcing_name_pressure**: forcing air pressure [Pa]

* **forcing_name_sw_radiation**: forcing downward shortwave radiation [W/m2]

* **forcing_name_lw_radiation**: forcing downward longwave radiation [W/m2]    
                         
                         