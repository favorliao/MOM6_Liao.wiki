Describe the input files
summary:
## atmos_mosaic_tile1Xland_mosaic_tile1.nc 
    tile1_cell is the i and j number that land and atmospheric model contact, in other words, dry points in the grid.

## atmos_mosaic_tile1Xocean_mosaic_tile1.nc 
    tile1_cell is the i and j number that ocean and atmospheric model contact, in other words, wet points in the grid.

## land_mosaic_tile1Xocean_mosaic_tile1.nc
    tile1_cell is the i and j number that ocean and atmospheric model contact, in other words, wet points in the grid.

## grid_spec.nc
    include almost all files needed for MOM6,  
    atm_mosaic_file = "ocean_mosaic.nc", 
    lnd_mosaic_file = "ocean_mosaic.nc" ; 
    ocn_mosaic_file = "ocean_mosaic.nc" ; 
    ocn_topog_file = "ocean_topog.nc" ; 
    aXo_file =   "atmos_mosaic_tile1Xocean_mosaic_tile1.nc" ; 
    aXl_file = "atmos_mosaic_tile1Xland_mosaic_tile1.nc" ; 
    lXo_file = "land_mosaic_tile1Xocean_mosaic_tile1.nc" ;

## land_mask.nc
## ocean_mask.nc
## ocean_hgrid.nc
    include y,x,dy,dx,area,angle_dx which can cover all u,v,tracer,psi points
## ocean_topog.nc
    include: depth, iEdit, jEdit, std, zEdit, h2
## tidal_amplitude.nc


  

## atmos_mosaic_tile1Xocean_mosaic_tile1.nc 
```
[enhuil@tigressdata2: INPUT]$ ncdump -h atmos_mosaic_tile1Xocean_mosaic_tile1.nc
netcdf atmos_mosaic_tile1Xocean_mosaic_tile1 {
dimensions:
	string = 255 ;
	ncells = 269496 ;
	two = 2 ;
variables:
	char contact(string) ;
		contact:standard_name = "grid_contact_spec" ;
		contact:contact_type = "exchange" ;
		contact:parent1_cell = "tile1_cell" ;
		contact:parent2_cell = "tile2_cell" ;
		contact:xgrid_area_field = "xgrid_area" ;
		contact:distant_to_parent1_centroid = "tile1_distance" ;
		contact:distant_to_parent2_centroid = "tile2_distance" ;
	int tile1_cell(ncells, two) ;
		tile1_cell:standard_name = "parent_cell_indices_in_mosaic1" ;
        #tile1_cell is the i and j number that ocean and atmospheric model contact, in other words, wet points in 
         the grid.
	int tile2_cell(ncells, two) ;
		tile2_cell:standard_name = "parent_cell_indices_in_mosaic2" ;
	double xgrid_area(ncells) ;
		xgrid_area:standard_name = "exchange_grid_area" ;
		xgrid_area:units = "m2" ;
	double tile1_distance(ncells, two) ;
		tile1_distance:standard_name = "distance_from_parent1_cell_centroid" ;
	double tile2_distance(ncells, two) ;
		tile2_distance:standard_name = "distance_from_parent2_cell_centroid" ;

// global attributes:
		:grid_version = "0.2" ;
		:code_version = "$Name:  $" ;
		:history = "../fre_nctools/tools/make_quick_mosaic/make_quick_mosaic --reproduce_siena --input_mosaic ocean_mosaic.nc --mosaic_name grid_spec --ocean_topog ocean_topog.nc" ;
}
```
## land_mosaic_tile1Xocean_mosaic_tile1.nc
```
[enhuil@tigressdata2: INPUT]$ ncdump -h land_mosaic_tile1Xocean_mosaic_tile1.nc
netcdf land_mosaic_tile1Xocean_mosaic_tile1 {
dimensions:
	string = 255 ;
	ncells = 269496 ;
	two = 2 ;
variables:
	char contact(string) ;
		contact:standard_name = "grid_contact_spec" ;
		contact:contact_type = "exchange" ;
		contact:parent1_cell = "tile1_cell" ;
		contact:parent2_cell = "tile2_cell" ;
		contact:xgrid_area_field = "xgrid_area" ;
		contact:distant_to_parent1_centroid = "tile1_distance" ;
		contact:distant_to_parent2_centroid = "tile2_distance" ;
	int tile1_cell(ncells, two) ;
		tile1_cell:standard_name = "parent_cell_indices_in_mosaic1" ;
	int tile2_cell(ncells, two) ;
		tile2_cell:standard_name = "parent_cell_indices_in_mosaic2" ;
	double xgrid_area(ncells) ;
		xgrid_area:standard_name = "exchange_grid_area" ;
		xgrid_area:units = "m2" ;
	double tile1_distance(ncells, two) ;
		tile1_distance:standard_name = "distance_from_parent1_cell_centroid" ;
	double tile2_distance(ncells, two) ;
		tile2_distance:standard_name = "distance_from_parent2_cell_centroid" ;

// global attributes:
		:grid_version = "0.2" ;
		:code_version = "$Name:  $" ;
		:history = "../fre_nctools/tools/make_quick_mosaic/make_quick_mosaic --reproduce_siena --input_mosaic ocean_mosaic.nc --mosaic_name grid_spec --ocean_topog ocean_topog.nc" ;
}
```

##grid_spec.nc
```
[enhuil@tigressdata2: INPUT]$ ncdump grid_spec.nc
netcdf grid_spec {
dimensions:
	string = 255 ;
	nfile_aXo = 1 ;
	nfile_aXl = 1 ;
	nfile_lXo = 1 ;
variables:
	char atm_mosaic_dir(string) ;
		atm_mosaic_dir:standard_name = "directory_storing_atmosphere_mosaic" ;
	char atm_mosaic_file(string) ;
		atm_mosaic_file:standard_name = "atmosphere_mosaic_file_name" ;
	char atm_mosaic(string) ;
		atm_mosaic:standard_name = "atmosphere_mosaic_name" ;
	char lnd_mosaic_dir(string) ;
		lnd_mosaic_dir:standard_name = "directory_storing_land_mosaic" ;
	char lnd_mosaic_file(string) ;
		lnd_mosaic_file:standard_name = "land_mosaic_file_name" ;
	char lnd_mosaic(string) ;
		lnd_mosaic:standard_name = "land_mosaic_name" ;
	char ocn_mosaic_dir(string) ;
		ocn_mosaic_dir:standard_name = "directory_storing_ocean_mosaic" ;
	char ocn_mosaic_file(string) ;
		ocn_mosaic_file:standard_name = "ocean_mosaic_file_name" ;
	char ocn_mosaic(string) ;
		ocn_mosaic:standard_name = "ocean_mosaic_name" ;
	char ocn_topog_dir(string) ;
		ocn_topog_dir:standard_name = "directory_storing_ocean_topog" ;
	char ocn_topog_file(string) ;
		ocn_topog_file:standard_name = "ocean_topog_file_name" ;
	char aXo_file(nfile_aXo, string) ;
		aXo_file:standard_name = "atmXocn_exchange_grid_file" ;
	char aXl_file(nfile_aXl, string) ;
		aXl_file:standard_name = "atmXlnd_exchange_grid_file" ;
	char lXo_file(nfile_lXo, string) ;
		lXo_file:standard_name = "lndXocn_exchange_grid_file" ;

// global attributes:
		:grid_version = "0.2" ;
		:code_version = "$Name:  $" ;
		:history = "../fre_nctools/tools/make_quick_mosaic/make_quick_mosaic --reproduce_siena --input_mosaic ocean_mosaic.nc --mosaic_name grid_spec --ocean_topog ocean_topog.nc" ;
data:

 atm_mosaic_dir = "./" ;

 atm_mosaic_file = "ocean_mosaic.nc" ;

 atm_mosaic = "atmos_mosaic" ;

 lnd_mosaic_dir = "./" ;

 lnd_mosaic_file = "ocean_mosaic.nc" ;

 lnd_mosaic = "land_mosaic" ;

 ocn_mosaic_dir = "./" ;

 ocn_mosaic_file = "ocean_mosaic.nc" ;

 ocn_mosaic = "ocean_mosaic" ;

 ocn_topog_dir = "./" ;

 ocn_topog_file = "ocean_topog.nc" ;

 aXo_file =
  "atmos_mosaic_tile1Xocean_mosaic_tile1.nc" ;

 aXl_file =
  "atmos_mosaic_tile1Xland_mosaic_tile1.nc" ;

 lXo_file =
  "land_mosaic_tile1Xocean_mosaic_tile1.nc" ;
}
```

## ocean_mosaic.nc
```
[enhuil@tigressdata2: INPUT]$ ncdump ocean_mosaic.nc
netcdf ocean_mosaic {
dimensions:
	ntiles = 1 ;
	ncontact = 2 ;
	string = 255 ;
variables:
	char mosaic(string) ;
		mosaic:standard_name = "grid_mosaic_spec" ;
		mosaic:children = "gridtiles" ;
		mosaic:contact_regions = "contacts" ;
		mosaic:grid_descriptor = "" ;
	char gridlocation(string) ;
		gridlocation:standard_name = "grid_file_location" ;
	char gridfiles(ntiles, string) ;
	char gridtiles(ntiles, string) ;
	char contacts(ncontact, string) ;
		contacts:standard_name = "grid_contact_spec" ;
		contacts:contact_type = "boundary" ;
		contacts:alignment = "true" ;
		contacts:contact_index = "contact_index" ;
		contacts:orientation = "orient" ;
	char contact_index(ncontact, string) ;
		contact_index:standard_name = "starting_ending_point_index_of_contact" ;

// global attributes:
		:grid_version = "0.2" ;
		:code_version = "$Name: fre-nctools-bronx-10 $" ;
		:history = "../fre_nctools/tools/make_solo_mosaic/make_solo_mosaic --num_tiles 1 --dir . --mosaic_name ocean_mosaic --tile_file ocean_hgrid.nc --periodx 360." ;
data:

 mosaic = "ocean_mosaic" ;

 gridlocation = "./" ;

 gridfiles =
  "ocean_hgrid.nc" ;

 gridtiles =
  "tile1" ;

 contacts =
  "ocean_mosaic:tile1::ocean_mosaic:tile1",
  "ocean_mosaic:tile1::ocean_mosaic:tile1" ;

 contact_index =
  "1440:1440,1:1152::1:1,1:1152",
  "1:720,1152:1152::1440:721,1152:1152" ;
}
```
## tidal_amplitude
```
[enhuil@tigressdata2: INPUT]$ ncdump -h tidal_amplitude.nc
netcdf tidal_amplitude {
dimensions:
	ny = 576 ;
	nx = 720 ;
variables:
	double ny(ny) ;
		ny:units = "degrees_north" ;
		ny:cartesian_axis = "Y" ;
	double nx(nx) ;
		nx:units = "degrees_east" ;
		nx:cartesian_axis = "X" ;
	float tideamp(ny, nx) ;
		tideamp:_FillValue = -1.e+20f ;
		tideamp:missing_value = -1.e+20f ;
		tideamp:units = "m s-1" ;
}
```
