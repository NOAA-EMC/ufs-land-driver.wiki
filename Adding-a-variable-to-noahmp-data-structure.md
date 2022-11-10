1. ufsLandNoahMPType.f90: add a variable to the appropriate data substructure

for example, to add sensible_heat_total to the flux substructure

`  type(real1d)  :: sensible_heat_total     ! total sensible heat [W/m2] [+ to atm]`

2. ufsLandNoahMPType.f90: call variable init for the appropriate data type (Int1d, Real1d, Real2d) adding variable name, size, long name, units; these are sorted in the file by the substructure so place the call in the correct section

generic: 

    call InitReal1d(this%substructure%variable_name , &
                    size                            , &
                    "variable_name"                 , &
                    "long name for netcdf"          , &
                    "units"                         , &
                    namelist%output_names, namelist%restart_names)

specific for sensible_heat_total:

    call InitReal1d(this%flux%sensible_heat_total  , &
                    vector_length                  , &
                    "sensible_heat_total"          , &
                    "composite sensible heat flux" , &
                    "W/m2"                         , &
                    namelist%output_names, namelist%restart_names)

3. ufsLandGenericIO.f90: add Define, Write, Read (3 places) to control IO

for sensible_heat_total:

     if((noahmp%flux%sensible_heat_total%restart_flag .and. io_type == restart) .or. &
       (noahmp%flux%sensible_heat_total%output_flag  .and. io_type == output )) &
         call Define1dReal(noahmp%flux%sensible_heat_total, ncid, realtype, dim_id_loc, dim_id_time)

     if((noahmp%flux%sensible_heat_total%restart_flag .and. io_type == restart) .or. &
       (noahmp%flux%sensible_heat_total%output_flag  .and. io_type == output )) &
        call Write1dReal(noahmp%flux%sensible_heat_total, ncid,   &
         start = (/namelist%subset_start,1/), count = (/namelist%subset_length, 1/))

     if(noahmp%flux%sensible_heat_total%restart_flag) &
       call Read1dReal(noahmp%flux%sensible_heat_total, ncid,   &
        start = (/namelist%subset_start,1/), count = (/namelist%subset_length, 1/))
