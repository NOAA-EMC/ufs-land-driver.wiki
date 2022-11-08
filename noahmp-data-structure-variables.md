| data structure                          | dim 1        | dim 2     | dim 3      | variable name                | long name                                                         | units |
| --------------------------              | --------     | -----     | -----      | -------------                | ----------                                                        | ----- |
| this%static%vegetation_category         | vector_length|           |            | "vegetation_category"        | "categorical vegetation type"                                     | "" |
| this%static%soil_category               | vector_length|           |            | "soil_category"              | "categorical soil type"                                           | "" |
| this%static%slope_category              | vector_length|           |            | "slope_category"             | "categorical slope type"                                          | "" |
| this%static%soil_interface_depth        | vector_length|           |            | "soil_interface_depth"       | "depths of soil interface"                                        | "m" |
| this%static%ice_flag                    | vector_length|           |            | "ice_flag"                   | "ice flag: 1->ice"                                                | "" |
| this%static%surface_type                | vector_length|           |            | "surface_type"               | "surface type flag: 1->soil; 2->lake"                             | "" |
| this%static%crop_type                   | vector_length|           |            | "crop_type"                  | "categorical crop type"                                           | "" |
| this%static%temperature_soil_bot        | vector_length|           |            | "temperature_soil_bot"       | "deep soil temperature boundary condition"                        | "K" |
| this%model%latitude                     | vector_length|           |            | "latitude"                   | "grid cell latitude"                                              | "degrees_north" |
| this%model%cosine_zenith                | vector_length|           |            | "cosine_zenith"              | "cosine of solar zenith angle"                                    | "-" |
| this%model%forcing_height               | vector_length|           |            | "forcing_height"             | "height of forcing"                                               | "m" |
| this%model%vegetation_fraction          | vector_length|           |            | "vegetation_fraction"        | "vegetation areal coverage on grid"                               | "fraction" |
| this%model%max_vegetation_frac          | vector_length|           |            | "max_vegetation_frac"        | "maximum vegetation areal coverage on grid"                       | "fraction" |                             
| this%model%snow_levels                  | vector_length|           |            | "snow_levels"                | "active snow levels"                                              | "-" |
| this%model%interface_depth              | vector_length| snow_index| soil_levels| "interface_depth"            | "depth to layer bottom from snow surface"                         | "m" |
| this%model%snow_soil_thickness          | vector_length| snow_index| soil_levels| "snow_soil_thickness"        | "thickness of snow/soil level"                                    | "m" |
| this%model%leaf_area_index              | vector_length|           |            | "leaf_area_index"            | "leaf area per grid area"                                         | "-" |
| this%model%stem_area_index              | vector_length|           |            | "stem_area_index"            | "stem area per grid area"                                         | "-" |
| this%model%growing_deg_days             | vector_length|           |            | "growing_deg_days"           | "accumulated growing degree days"                                 | "K" |
| this%model%plant_growth_stage           | vector_length|           |            | "plant_growth_stage"         | "plant growth stage"                                              | "-" |
| this%model%cm_noahmp                    | vector_length|           |            | "cm_noahmp"                  | "surface exchange coeff for momentum"                             | "m/s" |
| this%model%ch_noahmp                    | vector_length|           |            | "ch_noahmp"                  | "surface exchange coeff heat/moisture"                            | "m/s" |
| this%model%ch_vegetated                 | vector_length|           |            | "ch_vegetated"               | "surface exchange coeff heat/moisture over vegetated fraction"    | "m/s" |
| this%model%ch_bare_ground               | vector_length|           |            | "ch_bare_ground"             | "surface exchange coeff heat/moisture over bare fraction"         | "m/s" |
| this%model%ch_leaf                      | vector_length|           |            | "ch_leaf"                    | "surface exchange coeff heat/moisture at leaf surface"            | "m/s" |
| this%model%ch_below_canopy              | vector_length|           |            | "ch_below_canopy"            | "surface exchange coeff heat/moisture below canopy"               | "m/s" |
| this%model%ch_vegetated_2m              | vector_length|           |            | "ch_vegetated_2m"            | "2m surface exchange coeff heat/moisture over vegetated fraction" | "m/s" |
| this%model%ch_bare_ground_2m            | vector_length|           |            | "ch_bare_ground_2m"          | "2m surface exchange coeff heat/moisture over bare fraction"      | "m/s" |
| this%model%friction_velocity            | vector_length|           |            | "friction_velocity"          | "friction velocity"                                               | "m/s" |
| this%model%rs_sunlit                    | vector_length|           |            | "rs_sunlit"                  | "sunlit leaf stomatal resistance"                                 | "s/m" |
| this%model%rs_shaded                    | vector_length|           |            | "rs_shaded"                  | "shaded leaf stomatal resistance"                                 | "s/m" |
| this%model%leaf_air_resistance          | vector_length|           |            | "leaf_air_resistance"        | "leaf boundary layer resistance"                                  | "s/m" |
| this%model%pbl_height                   | vector_length|           |            | "pbl_height"                 | "height of planetary boundary layer"                              | "m" |
| this%model%mo_length_inverse            | vector_length|           |            | "mo_length_inverse"          | "reciprocal of M-O length"                                        | "1/m" |
| this%model%heat_flux_multiplier         | vector_length|           |            | "heat_flux_multiplier"       | "heat flux multiplier"                                            | "W/m^2/K" |
| this%model%moisture_flux_multiplier     | vector_length|           |            | "moisture_flux_multiplier"   | "moisture flux multiplier"                                        | "kg/m^2/s" |
| this%forcing%temperature_forcing        | vector_length|           |            | "temperature_forcing"        | "temperature at forcing level"                                    | "K" |
| this%forcing%specific_humidity_forcing  | vector_length|           |            | "specific_humidity_forcing"  | "specific humidtiy at forcing level"                              | "kg/kg" |
| this%forcing%surface_pressure_forcing   | vector_length|           |            | "surface_pressure_forcing"   | "atmospheric pressure at surface"                                 | "Pa" |
| this%forcing%wind_speed_forcing         | vector_length|           |            | "wind_speed_forcing"         | "wind speed at forcing level"                                     | "m/s" |
| this%forcing%downward_longwave_forcing  | vector_length|           |            | "downward_longwave_forcing"  | "surface downward longwave forcing"                               | "W/m2" |
| this%forcing%downward_shortwave_forcing | vector_length|           |            | "downward_shortwave_forcing" | "surface downward shortwave forcing"                              | "W/m2" |
| this%forcing%precipitation_forcing      | vector_length|           |            | "precipitation_forcing"      | "precipitation forcing"                                           | "mm/s" |
| this%forcing%precip_convective          | vector_length|           |            | "precip_convective"          | "convective component of precipitation"                           | "mm/s" |
| this%forcing%precip_non_convective      | vector_length|           |            | "precip_non_convective"      | "non-convective component of precipitation"                       | "mm/s" |
| this%forcing%precip_snow                | vector_length|           |            | "precip_snow"                | "snow precipitation"                                              | "mm/s" |
| this%forcing%precip_graupel             | vector_length|           |            | "precip_graupel"             | "graupel precipitation"                                           | "mm/s" |
| this%forcing%precip_hail                | vector_length|           |            | "precip_hail"                | "hail precipitation"                                              | "mm/s" |
| this%forcing%snowfall                   | vector_length|           |            | "snowfall"                   | "land model partitioned snowfall"                                 | "mm/s" |
| this%forcing%rainfall                   | vector_length|           |            | "rainfall"                   | "land model partitioned rainfall"                                 | "mm/s" |
| this%diag%z0_total                      | vector_length|           |            | "z0_total"                   | "grid composite surface roughness sent to atmosphere"             | "m" |
| this%diag%albedo_total                  | vector_length|           |            | "albedo_total"               | "grid composite albedo"                                           | "fraction" |
| this%diag%albedo_direct                 | vector_length|          1|           2| "albedo_direct"              | "surface albedo - direct vis(1)/nir(2)"                           | "fraction" |
| this%diag%albedo_diffuse                | vector_length|          1|           2| "albedo_diffuse"             | "surface albedo - diffuse vis(1)/nir(2)"                          | "fraction" |
| this%diag%albedo_direct_snow            | vector_length|          1|           2| "albedo_direct_snow"         | "snow albedo - direct vis(1)/nir(2)"                              | "fraction" |
| this%diag%albedo_diffuse_snow           | vector_length|          1|           2| "albedo_diffuse_snow"        | "snow albedo - diffuse vis(1)/nir(2)"                             | "fraction" |
| this%diag%emissivity_total              | vector_length|           |            | "emissivity_total"           | "grid composite surface emissivity"                               | "-" |
| this%diag%canopy_gap_fraction           | vector_length|           |            | "canopy_gap_fraction"        | "between-canopy gap fraction"                                     | "fraction" |
| this%diag%incanopy_gap_fraction         | vector_length|           |            | "incanopy_gap_fraction"      | "within-canopy gap fraction"                                      | "fraction" |
| this%diag%precip_frozen_frac            | vector_length|           |            | "precip_frozen_frac"         | "precipitation frozen fraction"                                   | "fraction" |
| this%diag%snow_cover_fraction           | vector_length|           |            | "snow_cover_fraction"        | "snow cover fraction"                                             | "fraction" |
| this%diag%canopy_wet_fraction           | vector_length|           |            | "canopy_wet_fraction"        | "wetted or snowed fraction of canopy"                             | "fraction" |
| this%diag%canopy_water                  | vector_length|           |            | "canopy_water"               | "canopy moisture content"                                         | "m" |
| this%diag%depth_water_table             | vector_length|           |            | "depth_water_table"          | "depth to watertable"                                             | "m" |
| this%diag%lai_sunlit                    | vector_length|           |            | "lai_sunlit"                 | "sunlit leaf area index"                                          | "m2/m2" |
| this%diag%lai_shaded                    | vector_length|           |            | "lai_shaded"                 | "shaded leaf area index"                                          | "m2/m2" |
| this%diag%snow_ice_frac_old             | vector_length| snow_index|           0| "snow_ice_frac_old"          | "snow/ice fraction at last timestep"                              | "fraction" |
| this%diag%snow_albedo_old               | vector_length|           |            | "snow_albedo_old"            | "snow albedo at last timestep"                                    | "fraction" |
| this%diag%evaporation_potential         | vector_length|           |            | "evaporation_potential"      | "potential evaporation"                                           | "mm/s" |
| this%diag%soil_moisture_total           | vector_length|           |            | "soil_moisture_total"        | "total soil moisture in all levels"                               | "mm" |
| this%diag%temperature_veg_2m            | vector_length|           |            | "temperature_veg_2m"         | "2-m air temperature over vegetation fraction"                    | "K" |
| this%diag%temperature_bare_2m           | vector_length|           |            | "temperature_bare_2m"        | "2-m air temperature over bare ground fraction"                   | "K" |
| this%diag%temperature_2m                | vector_length|           |            | "temperature_2m"             | "composite 2-m air temperature"                                   | "K" |
| this%diag%spec_humidity_veg_2m          | vector_length|           |            | "spec_humidity_veg_2m"       | "2-m air specific humidity over vegetation fraction"              | "kg/kg" |
| this%diag%spec_humidity_bare_2m         | vector_length|           |            | "spec_humidity_bare_2m"      | "2-m air specific humidity over vegetation fraction"              | "kg/kg" |
| this%diag%spec_humidity_2m              | vector_length|           |            | "spec_humidity_2m"           | "composite 2-m air specfic humidity"                              | "kg/kg" |
| this%diag%spec_humidity_surface         | vector_length|           |            | "spec_humidity_surface"      | "kg/kg"                                                           | "diagnostic specific humidity at sfc" |
| this%state%temperature_soil             | vector_length|          1| soil_levels| "temperature_soil"           | "soil level temperature"                                          | "K" |
| this%state%temperature_snow             | vector_length| snow_index|           0| "temperature_snow"           | "snow level temperature"                                          | "K" |
| this%state%temperature_canopy_air       | vector_length|           |            | "temperature_canopy_air"     | "canopy air space temperature"                                    | "K" |
| this%state%temperature_radiative        | vector_length|           |            | "temperature_radiative"      | "composite surface radiative temperature"                         | "K" |
| this%state%temperature_leaf             | vector_length|           |            | "temperature_leaf"           | "leaf surface temperature"                                        | "K" |
| this%state%temperature_ground           | vector_length|           |            | "temperature_ground"         | "composite ground surface temperature"                            | "K" |
| this%state%temperature_bare_grd         | vector_length|           |            | "temperature_bare_grd"       | "bareground surface temperature"                                  | "K" |
| this%state%temperature_veg_grd          | vector_length|           |            | "temperature_veg_grd"        | "below-canopy ground surface temperature"                         | "K" |
| this%state%vapor_pres_canopy_air        | vector_length|           |            | "vapor_pres_canopy_air"      | "canopy air vapor pressure"                                       | "Pa" |
| this%state%soil_liquid_vol              | vector_length|          1| soil_levels| "soil_liquid_vol"            | "volumetric liquid content in soil level"                         | "m3/m3" |
| this%state%soil_moisture_vol            | vector_length|          1| soil_levels| "soil_moisture_vol"          | "volumetric moisture content in soil level"                       | "m3/m3" |
| this%state%snow_water_equiv             | vector_length|           |            | "snow_water_equiv"           | "snow water equivalent"                                           | "mm" |
| this%state%snow_level_ice               | vector_length| snow_index|           0| "snow_level_ice"             | "snow level ice content"                                          | "mm" |
| this%state%snow_level_liquid            | vector_length| snow_index|           0| "snow_level_liquid"          | "snow level liquid content"                                       | "mm" |
| this%state%canopy_liquid                | vector_length|           |            | "canopy_liquid"              | "canopy-intercepted liquid"                                       | "mm" |
| this%state%canopy_ice                   | vector_length|           |            | "canopy_ice"                 | "canopy-intercepted ice"                                          | "mm" |
| this%state%aquifer_water                | vector_length|           |            | "aquifer_water"              | "water storage in aquifer"                                        | "mm" |
| this%state%saturated_water              | vector_length|           |            | "saturated_water"            | "water in aquifer + saturated soil"                               | "mm" |
| this%state%lake_water                   | vector_length|           |            | "lake_water"                 | "lake water storage"                                              | "mm" |
| this%state%soil_moisture_wtd            | vector_length|           |            | "soil_moisture_wtd"          | "soil water content between bottom of the soil and watertable"    | "m3/m3" |
| this%state%eq_soil_water_vol            | vector_length|          1| soil_levels| "eq_soil_water_vol"          | "equilibrium soil water content"                                  | "m3/m3" |
| this%state%leaf_carbon                  | vector_length|           |            | "leaf_carbon"                | "leaf carbon mass"                                                | "g/m2" |
| this%state%root_carbon                  | vector_length|           |            | "root_carbon"                | "fine roots carbon mass"                                          | "g/m2" |
| this%state%stem_carbon                  | vector_length|           |            | "stem_carbon"                | "stem carbon mass"                                                | "g/m2" |
| this%state%wood_carbon                  | vector_length|           |            | "wood_carbon"                | "wood (incl.woodyroots) carbon mass"                              | "g/m2" |
| this%state%soil_carbon_stable           | vector_length|           |            | "soil_carbon_stable"         | "stable soil carbon mass"                                         | "g/m2" |
| this%state%soil_carbon_fast             | vector_length|           |            | "soil_carbon_fast"           | "short-lived soil carbon mass"                                    | "g/m2" |
| this%state%grain_carbon                 | vector_length|           |            | "grain_carbon"               | "grain carbon mass"                                               | "g/m2" |
| this%state%foliage_nitrogen             | vector_length|           |            | "foliage_nitrogen"           | "foliage nitrogen"                                                | "percent" |
| this%state%snow_water_equiv_old         | vector_length|           |            | "snow_water_equiv_old"       | "snowwater equivalent at last timestep"                           | "mm" |
| this%state%snow_depth                   | vector_length|           |            | "snow_depth"                 | "snow depth"                                                      | "m" |
| this%state%snow_age                     | vector_length|           |            | "snow_age"                   | "non-dimensional snow age"                                        | "-" |
| this%flux%sw_absorbed_total             | vector_length|           |            | "sw_absorbed_total"          | "total absorbed solar radiation"                                  | "W/m2" | 
| this%flux%sw_reflected_total            | vector_length|           |            | "sw_reflected_total"         | "total reflected solar radiation"                                 | "W/m2" | 
| this%flux%lw_absorbed_total             | vector_length|           |            | "lw_absorbed_total"          | "total net longwave radiation"                                    | "W/m2" | 
| this%flux%sensible_heat_total           | vector_length|           |            | "sensible_heat_total"        | "composite sensible heat flux"                                    | "W/m2" | 
| this%flux%transpiration_heat            | vector_length|           |            | "transpiration_heat"         | "plant transpiration heat flux"                                   | "W/m2" | 
| this%flux%latent_heat_canopy            | vector_length|           |            | "latent_heat_canopy"         | "canopy evaporation heat flux"                                    | "W/m2" | 
| this%flux%latent_heat_ground            | vector_length|           |            | "latent_heat_ground"         | "direct soil latent heat flux"                                    | "W/m2" | 
| this%flux%latent_heat_total             | vector_length|           |            | "latent_heat_total"          | "total grid latent heat flux"                                     | "W/m2" | 
| this%flux%ground_heat_total             | vector_length|           |            | "ground_heat_total"          | "total heat flux into surface"                                    | "W/m2" | 
| this%flux%precip_adv_heat_total         | vector_length|           |            | "precip_adv_heat_total"      | "composite precipitation advected heat"                           | "W/m2" | 
| this%flux%sw_absorbed_veg               | vector_length|           |            | "sw_absorbed_veg"            | "solar radiation absorbed by vegetation"                          | "W/m2" | 
| this%flux%sw_absorbed_ground            | vector_length|           |            | "sw_absorbed_ground"         | "solar radiation absorbed by ground"                              | "W/m2" | 
| this%flux%lw_absorbed_grd_veg           | vector_length|           |            | "lw_absorbed_grd_veg"        | "below-canopy ground absorbed longwave radiation"                 | "W/m2" | 
| this%flux%lw_absorbed_leaf              | vector_length|           |            | "lw_absorbed_leaf"           | "leaf absorbed longwave radiation"                                | "W/m2" | 
| this%flux%lw_absorbed_grd_bare          | vector_length|           |            | "lw_absorbed_grd_bare"       | "bare ground net longwave radiation"                              | "W/m2" | 
| this%flux%sensible_heat_grd_veg         | vector_length|           |            | "sensible_heat_grd_veg"      | "below-canopy ground sensible heat flux"                          | "W/m2" | 
| this%flux%sensible_heat_leaf            | vector_length|           |            | "sensible_heat_leaf"         | "leaf-to-canopy sensible heat flux"                               | "W/m2" | 
| this%flux%sensible_heat_grd_bar         | vector_length|           |            | "sensible_heat_grd_bar"      | "bare ground sensible heat flux"                                  | "W/m2" | 
| this%flux%latent_heat_trans             | vector_length|           |            | "latent_heat_trans"          | "transpiration heat flux"                                         | "W/m2" | 
| this%flux%latent_heat_leaf              | vector_length|           |            | "latent_heat_leaf"           | "leaf evaporation heat flux"                                      | "W/m2" | 
| this%flux%latent_heat_grd_veg           | vector_length|           |            | "latent_heat_grd_veg"        | "below-canopy ground evaporation heat flux"                       | "W/m2" | 
| this%flux%latent_heat_grd_bare          | vector_length|           |            | "latent_heat_grd_bare"       | "bare ground evaporation heat flux"                               | "W/m2" | 
| this%flux%snow_sublimation              | vector_length|           |            | "snow_sublimation"           | "snow sublimation"                                                | "mm/s" |
| this%flux%ground_heat_veg               | vector_length|           |            | "ground_heat_veg"            | "below-canopy ground heat flux"                                   | "W/m2" | 
| this%flux%ground_heat_bare              | vector_length|           |            | "ground_heat_bare"           | "bare ground heat flux"                                           | "W/m2" | 
| this%flux%precip_adv_heat_veg           | vector_length|           |            | "precip_adv_heat_veg"        | "precipitation advected heat - vegetation"                        | "W/m2" | 
| this%flux%precip_adv_heat_grd_v         | vector_length|           |            | "precip_adv_heat_grd_v"      | "precipitation advected heat - below-canopy"                      | "W/m2" | 
| this%flux%precip_adv_heat_grd_b         | vector_length|           |            | "precip_adv_heat_grd_b"      | "precipitation advected heat - bare ground"                       | "W/m2" | 
| this%flux%transpiration                 | vector_length|           |            | "transpiration"              | "transpiration water flux"                                        | "mm/s" |
| this%flux%evaporation_canopy            | vector_length|           |            | "evaporation_canopy"         | "canopy evaporation water flux"                                   | "mm/s" |
| this%flux%evaporation_soil              | vector_length|           |            | "evaporation_soil"           | "soil surface evaporation water flux"                             | "mm/s" |
| this%flux%runoff_surface                | vector_length|           |            | "runoff_surface"             | "surface runoff water flux"                                       | "mm/s" |
| this%flux%runoff_baseflow               | vector_length|           |            | "runoff_baseflow"            | "drainage runoff water flux"                                      | "mm/s" |
| this%flux%snowmelt_out                  | vector_length|           |            | "snowmelt_out"               | "snowmelt out bottom of pack"                                     | "mm/s" |
| this%flux%snowmelt_shallow              | vector_length|           |            | "snowmelt_shallow"           | "shallow snowmelt"                                                | "mm/timestep" |
| this%flux%snowmelt_shallow_1            | vector_length|           |            | "snowmelt_shallow_1"         | "additional shallow snowmelt"                                     | "mm/timestep" |
| this%flux%snowmelt_shallow_2            | vector_length|           |            | "snowmelt_shallow_2"         | "additional shallow snowmelt"                                     | "mm/timestep" |
| this%flux%deep_recharge                 | vector_length|           |            | "deep_recharge"              | "recharge to the watertable when deep"                            | "m" |
| this%flux%recharge                      | vector_length|           |            | "recharge"                   | "recharge to the watertable when shallow"                         | "m" |
| this%flux%par_absorbed                  | vector_length|           |            | "par_absorbed"               | "absorbed photosynthesis active radiation"                        | "W/m2" | 
| this%flux%photosynthesis                | vector_length|           |            | "photosynthesis"             | "total photosynthesis"                                            | "umolCO2/m2/s" |
| this%flux%net_eco_exchange              | vector_length|           |            | "net_eco_exchange"           | "net ecosystem exchange"                                          | "g/m2/sCO2" |
| this%flux%global_prim_prod              | vector_length|           |            | "global_prim_prod"           | "global primary production"                                       | "g/m2/sC" |
| this%flux%net_prim_prod                 | vector_length|           |            | "net_prim_prod"              | "net primary productivity"                                        | "g/m2/sC" |
