Describe the input files

## atmos_mosaic_tile1Xland_mosaic_tile1.nc 
    tile1_cell is the i and j number that land and atmospheric model contact. 
    In other words, dry points in the grid.
<details><summary>making codes</summary>
<p>

```
make_solo_mosaic --num_tiles ntiles --dir directory [--mosaic_name mosaic_name] 
                 [--tile_file tile_file] [--periodx #] [--periody #]             
                                                                                 
make_solo_mosaic generates Mosaic information between tiles. The mosaic          
information includes: list of tile files, list of contact region                 
specified by index, contact type.                                                
                                                                                 
make_solo_mosaic takes the following flags:                                      
                                                                                 
REQUIRED:                                                                        
                                                                                 
--num_tiles ntiles     Number of tiles in the mosaic.                            
                                                                                 
--dir directory        The directory that contains all the tile grid file.       
                                                                                 
OPTIONAL FLAGS                                                                   
                                                                                 
--mosaic_name name     mosaic name. The output file will be mosaic_name.nc.      
                       default is 'mosaic'.                                      
                                                                                 
--tile_file tile_file  Grid file name of all tiles in the mosaic. The file name  
                       should be relative file name ( exclude the absolute       
                       file path). The absolute file path will be dir/tile_file. 
                       If this option is not specified, the tile_file will be    
                       'horizontal_grid.tile#.nc'                                
                                                                                 
--periodx #             Specify the period in x-direction of mosaic. Default     
                        value is 0 (not periodic).                               
                                                                                 
--periody #             Specify the period in y-direction of mosaic. Default     
                        value is 0 (not periodic).    

```

</p>
</details>


<details><summary>ncdump details</summary>
<p>

```ncdump
[enhuil@tigressdata2: INPUT]$ ncdump -h atmos_mosaic_tile1Xland_mosaic_tile1.nc
netcdf atmos_mosaic_tile1Xland_mosaic_tile1 {
dimensions:
	string = 255 ;
	ncells = 145224 ;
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

</p>
</details>


## atmos_mosaic_tile1Xocean_mosaic_tile1.nc 
    tile1_cell is the i and j number that ocean and atmospheric model contact. 
    In other words, wet points in the grid.
<details><summary>ncdump details</summary>
<p>

```ncdump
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

</p>
</details>

## land_mosaic_tile1Xocean_mosaic_tile1.nc
    tile1_cell is the i and j number that ocean and atmospheric model contact. 
    In other words, wet points in the grid.
<details><summary>ncdump details</summary>
<p>


```shell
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

</p>
</details>

## grid_spec.nc
    list the mosaic, tile, and topgraphy files  
    
<details><summary>ncdump details</summary>
<p>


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

</p>
</details>


## land_mask.nc
    land is 1
<details><summary>ncdump details</summary>
<p>


```
[enhuil@tigressdata2: INPUT]$ ncdump -h land_mask.nc
netcdf land_mask {
dimensions:
	nx = 720 ;
	ny = 576 ;
variables:
	double mask(ny, nx) ;
		mask:standard_name = "land fraction at T-cell centers" ;
		mask:units = "none" ;

// global attributes:
		:grid_version = "0.2" ;
		:code_version = "$Name:  $" ;
		:history = "../fre_nctools/tools/make_quick_mosaic/make_quick_mosaic --reproduce_siena --input_mosaic ocean_mosaic.nc --mosaic_name grid_spec --ocean_topog ocean_topog.nc" ;
}
```

</p>
</details>

## ocean_mask.nc
    ocean is 1
<details><summary>ncdump details</summary>
<p>


```
[enhuil@tigressdata2: INPUT]$ ncdump -h ocean_mask.nc
netcdf ocean_mask {
dimensions:
	nx = 720 ;
	ny = 576 ;
variables:
	double mask(ny, nx) ;
		mask:standard_name = "ocean fraction at T-cell centers" ;
		mask:units = "none" ;

// global attributes:
		:grid_version = "0.2" ;
		:code_version = "$Name:  $" ;
		:history = "../fre_nctools/tools/make_quick_mosaic/make_quick_mosaic --reproduce_siena --input_mosaic ocean_mosaic.nc --mosaic_name grid_spec --ocean_topog ocean_topog.nc" ;
}
```

</p>
</details>

## ocean_hgrid.nc
    The most important input file. It includes y,x,dy,dx,area,angle_dx which can cover all u,v,tracer,and psi points information.

<details><summary>making codes</summary>
<p>

```
make_hgrid
   make_hgrid --grid_type grid_type --my_grid_file my_grid_file                  
                  --nxbnds nxbnds --nybnds nybnds                                
                  --xbnds x(1),...,x(nxbnds) --ybnds y(1),...,y(nybnds)          
                  --nlon nlon(1),...nlon(nxbnds-1)                               
                  --nlat nlat(1),...nlat(nybnds-1)                               
                  --lat_join lat_join --num_lon num_lon --nratio nratio          
                  --simple_dx simple_dx --simple_dy simple_dy                    
                  --ndivx ndivx --ndivy ndivy --grid_name gridname               
                  --center center                                                
                                                                                 
   NOTE: This program can generate different types of horizontal grid. The       
         output data is on supergrid ( model grid size x refinement(=2) ).       
         For 'cubic_grid', six grid files which contain the grid information     
         for each tile will be generate, otherwise one file will be generated    
         you can specify the grid type through --grid_type. The value of         
         grid_type can be 'from_file', 'spectral_grid', 'spherical_grid',        
         'conformal_cubic_grid', 'gnomonic_ed' or 'simple_cartesian_grid',       
         with default value 'spherical_grid'. --nlon and --nlat                  
         must be specified to indicate supergrid size ( for cubic_grid,          
         --nlat is not needed because nlat has the same value as nlon.           
         --ndivx and --ndivy are optional arguments with default value 1.        
         Besides --nlon, --nlat, --ndivx and --ndivy, other optional and         
         requirement arguments for each type are,                                
                                                                                 
   1. 'from_file':              --my_grid_file must be specified. The grid    
                                specified in my_grid_file should be super grid   
                                vertex.                                          
   2. 'spectral_grid':          no other optional or required arguments.         
   3. 'regular_lonlat_grid':    --nxbnds, --nybnds --xbnds, --ybnds, must be     
                                specified to define the grid bounds.             
   4. 'tripolar_grid':          --nxbnds, --nybnds, --xbnds, --ybnds, must be    
                                specified to define the grid bounds. --lat_join  
                                is optional with default value 65.               
   5  'conformal_cubic_grid':   --nratio is optional argument.                   
   6  'gnomonic_ed'          :  equal distance gnomonic cubic grid.              
   6. 'simple_cartesian_grid':  --xbnds, --ybnds must be specified to define     
                                the grid bounds location and grid size. number   
                                of bounds must be 2 in both and x and            
                                y-direction. --simple_dx and --simple_dy must be 
                                specified to specify uniform cell length.        
                                                                                 
   make_hgrid take the following flags                                           
                                                                                 
   --grid_type grid_type      specify type of topography. See above for          
                              grid type option.                                                                                                                   
   --my_grid_file file        when this flag is present, the program will read   
                              grid information from 'my_grid_file'. The file     
                              format can be ascii file or netcdf file. Multiple  
                              file entry are allowed but the number should be    
                              less than MAXBOUNDS.                                
                                                                                 
   --nxbnds nxbnds            Specify number of zonal regions for varying        
                              resolution.                                        
                                                                                 
   --nybnds nybnds            Specify number of meridinal regions for varying    
                              resolution.                                        
                                                                                 
   --xbnds x(1),.,x(nxbnds)   Specify boundaries for defining zonal regions of   
                              varying resolution. When --tripolar is present,    
                              x also defines the longitude of the two new poles. 
                              nxbnds must be 2 and lon_start = x(1),             
                              lon_end = x(nxbnds) are longitude of the two       
                              new poles.                                         
                                                                                 
   --ybnds y(1),.,y(nybnds)   Specify boundaries for defining meridional         
                              regions of varying resolution                      
                                                                                 
   --nlon nlon(1),..,nlon(nxbnds-1) Number of model grid points(supergrid) for   
                                    each zonal regions of varying resolution.    
                                                                                 
   --nlat nlat(1),..,nlat(nybnds-1) Number of model grid points(supergid) for    
                                    each meridinal regions of varying resolution.
                                                                                 
   --lat_join lat_join        Specify latitude for joining spherical and rotated 
                              bipolar grid. Default value is 65 degree.          
                                                                                 
   --nratio nratio            Speicify the refinement ratio when calculating     
                              cell length and area of supergrid.                 
                                                                                 
   --simple_dx dimple_dx      Specify the uniform cell length in x-direction for 
                              simple cartesian grid.                             
                                                                                 
   --simple_dy dimple_dy      Specify the uniform cell length in y-direction for 
                              simple cartesian grid.                             
                                                                                 
   --ndivx ndivx              Specify number division in x-direction for each    
                              face, default value is 1.                          
                                                                                 
   --ndivy ndivy              Specify number division in y-direction for each    
                              face, default value is 1.                          
                                                                                 
   --grid_name grid_name      Specify the grid name. The output grid file name   
                              will be grid_name.nc if there is one tile and      
                              grid_name.tile#.nc if there is more than one tile. 
                              The default value will be horizontal_grid.         
                                                                                 
   --center center            Specify the center location of grid. The valid     
                              entry will be 'none', 't_cell' or 'c_cell' with    
                              default value 'none'. The grid refinement is       
                              assumed to be 2 in x and y-direction when center   
                              is not 'none'. 'c_cell' should be used for the grid
                              used in MOM4.                                      
                                                                                 
   Example                                                                       
                                                                                 
                                                                                 
   1. generating regular lon-lat grid (supergrid size 60x20)                     
      > make_hgrid --grid_type regular_lonlat_grid --nxbnd 2 --nybnd 2           
        --xbnd 0,30 --ybnd 50,60  --nlon 60 --nlat 20                            
                                                                                 
   2. generating tripolar grid with various grid resolution and C-cell centered  
      > make_hgrid --grid_type tripolar_grid --nxbnd 2 --nybnd 7 --xbnd -280,80  
                   --ybnd -82,-30,-10,0,10,30,90 --nlon 720                      
                   --nlat 104,48,40,40,48,120 --grid_name om3_grid               
                   --center c_cell  --periodx 360                                
                                                                                 
   3. generating simple cartesian grid(supergrid size 20x20)                     
      > make_hgrid --grid_type simple_cartesian_grid --xbnd 0,30 --ybnd 50,60    
                   --nlon 20 --nlat 20  --simple_dx 1000 --simple_dy 1000        
                                                                                 
   4. generating conformal cubic grid. (supergrid size 60x60 for each tile)      
      > make_hgrid --grid_type conformal_cubic_grid --nlon 60 --nratio 2         
                                                                                 
   5. generating gnomonic cubic grid with equal_dist_face_edge                   
      > make_hgrid --grid_type gnomonic_ed --nlon 60                             
                                                                                 
   7. generating spectral grid. (supergrid size 128x64)                          
      > make_hgrid --grid_type spectral_grid --nlon 128 --nlat 64                
                                                                                 
   7. Through    user-defined grids                                              
      > make_hgrid --grid_type from_file --my_grid_file my_grid_file          
                   --nlon 4 --nlat 4                                             
                                                                                 
       contents of sample my_grid_file                                           
         The first line of my_grid_file will be text ( will be ignored)          
         followed by nlon+1 lines of real value of x-direction supergrid bound   
         location. Then another line of text ( will be ignored), followed by     
         nlat+1 lines of real value of y-direction supergrid bound location.     
                                                                                 
         For example:                                                            
                                                                                 
            x-grid                                                               
            0.0                                                                  
            5.0                                                                  
            10.0                                                                 
            15.0                                                                 
            20.0                                                                 
            y-grid                                                               
            -10                                                                  
            10                                                                   
            20                                                                   
            30                                                                   
            40                           


```

</p>
</details>


<details><summary>ncdump details</summary>
<p>


```
[enhuil@tigressdata2: INPUT]$ ncdump -h ocean_hgrid.nc
netcdf ocean_hgrid {
dimensions:
	nyp = 1153 ;
	nxp = 1441 ;
	ny = 1152 ;
	nx = 1440 ;
	string = 255 ;
variables:
	char tile(string) ;
	double y(nyp, nxp) ;
		y:units = "degrees" ;
	double x(nyp, nxp) ;
		x:units = "degrees" ;
	double dy(ny, nxp) ;
		dy:units = "meters" ;
	double dx(nyp, nx) ;
		dx:units = "meters" ;
	double area(ny, nx) ;
		area:units = "m2" ;
	double angle_dx(nyp, nxp) ;
		angle_dx:units = "degrees" ;
}
```

</p>
</details>

## ocean_topog.nc
    include: depth, iEdit, jEdit, std, zEdit, h2

<details><summary>making codes</summary>
<p>

```
make_topog
   make_topog --mosaic mosaic_file [--topog_type topog_type]  [x_refine #] [y_refine #]  
              [--basin_depth #] [--bottom_depth #] [--min_depth #]                       
              [--topog_file topog_file]  [--topog_field topog_field]                     
              [--scale_factor #] [--num_filter_pass #] [--gauss_amp #]                   
              [--gauss_scale #] [--slope_x #] [--slope_y #] [--bowl_south #]             
              [--bowl_north #] [--bowl_west #] [--bowl_east #]                           
              [--fill_first_row] [--filter_topog] [--round_shallow]                      
              [--fill_shallow] [--deepen_shallow] [--smooth_topo_allow_deepening]        
              [--output output_file [--help]                                             
                                                                                         
   make_topog can generate topography for any Mosaic. The output file                    
   will contains the topography for each tile in the Mosaic. The field name in           
   the output topography file will be depth_tile# and it is positive down.               
   The topography data will be defined on model grid, the model grid size will be        
   supergrid grid size divided by refinement (x_refine, y_refine, default is 2).         
   --mosaic is a required option and all other options are optional, but                 
   some options are required depending on the choice of topog_type.                      
   Below specify the option (required or non-required) needed for every kind             
   of topog_type. when topog_type (--topog_type) is                                      
                                                                                         
     1. 'realistic':          --topog_file and --topog_field must be specified,          
                              --bottom_depth, --min_depth, --scale_factor,               
                              --num_filter_pass, --flat_bottom                           
                              --fill_first_row --adjust_topo --filter_topog              
                              --round_shallow] --fill_shallow --deepen_shallow]          
                              --smooth_topo_allow_deepening are optional arguments.      
     2.  'rectangular_basin': --basin_depth are optional arguments. Set basin_depth      
                                to 0 to get all land topography.                         
     3.  'gaussian':          --bottom_depth, --min_depth --gauss_amp, --gauss_scale,    
                              --slope_x, --slope_y are optional arguments.               
     4.. 'bowl':              --bottom_depth, --min_depth, --bowl_south, --bowl_north,   
                              --bowl_west, --bowl_east are optional arguments.           
     5. 'idealized':          --bottom_depth, --min_depth are optional arguments.        
                                                                                         
   generate_mosaic_topo take the following flags                                         
                                                                                         
   --mosaic mosaic_file          Specify the mosaic file where topography data located.  
                                                                                         
   --topog_type topog_type       Specify type of topography. Its value can be            
                                 'realistic', 'rectangular_basin', 'gaussian', 'bowl'    
                                 or 'idealized'. The default value is 'realistic'.       
                                                                                         
   --x_refine #                  specify the refinement ratio of model grid vs supergrid 
                                 ins x-directin. default value 2.                        
                                                                                         
   --y_refine #                  specify the refinement ratio of model grid vs supergrid 
                                 ins y-directin. default value 2.                        
                                                                                         
   --basin_depth #               Specify the basin depth when topog_type is              
                                 'rectangular_basin'. Default value is 5000 meter.       
                                                                                         
   --topog_file topog_file       Specify name of topograhy file (e.g. scripps,           
                                 navy_topo, ...)                                         
                                                                                         
   --topog_field topog_field     Specify name of topography field name in topog_file.    
                                                                                         
   --bottom_depth #              Specify maximum depth (or bottom depth) of ocean.       
                                 default value is 5000 meter.                            
                                                                                         
   --min_depth #                 Specify minimum depth of ocean.                         
                                 default value is 10 meter.                              
                                                                                         
   --scale_factor #              Specify scaling factor for topography data (e.g. -1 to  
                                 flip sign or 0.01 to convert from centimeters).         
                                 default value is 1.                                     
                                                                                         
   --num_filter_pass #           Specify number of passes of spatial filter              
                                 default value is 1.                                     
                                                                                         
   --gauss_amp #                 specify height of gaussian bump as percentage of ocean  
                                 depth. default value is 0.5.                            
                                                                                         
   --gauss_scale #               Specify width of gaussian bump as percentag e of        
                                 basin width. Default value is 0.25.                     
                                                                                         
   --slope_x #                   Specify rise of the ocean floor to the east for         
                                 the gaussian bump. Default value is 0.                  
                                                                                         
   --slope_y #                   Specify rise of the ocean floor to the north for        
                                 the gaussian bump. Default value is 0.                  
                                                                                         
   --bowl_south #                Specify southern boundary of Winton bowl.               
                                 Default value is 60.                                    
                                                                                         
   --bowl_north #                Specify northern boundary of Winton bowl.               
                                 Default value is 70.                                    
                                                                                         
   --bowl_west #                 Specify western boundary of Winton bowl.                
                                 Default value is 0.                                     
                                                                                         
   --bowl_east #                 Specify eastern boundary of Winton bowl.                
                                 Default value is 20.                                    
                                                                                         
   --fill_first_row              when specified, make first row of ocean model all       
                                 land points for ice model.                              
                                                                                         
   --filter_topog                When specified, apply filter to topography.             
                                                                                         
   --round_shallow               When specified, Make cells land if depth is less        
                                 than 1/2 mimumim depth, otherwise make ocean.           
                                                                                         
   --fill_shallow                When specified, Make cells less than minimum            
                                 depth land.                                             
                                                                                         
   --deepen_shallow              When specified, Make cells less than minimum            
                                 depth equal to minimum depth.                           
                                                                                         
   --smooth_topo_allow_deepening when specified, allow filter to deepen cells.           
                                                                                         
   --output output_file          The created netcdf file that contains mosaic            
                                 topography. Default value is 'topog.nc'                 
   --help                        Print out this message and then exit.                   
                                                                                         
   Example                                                                               
                                                                                         
   1. Generate 'realistic' topography                                                    
   > make_topog --mosaic mosaic.nc --topog_type realistic                                
                           --topog_file /archive/fms/mom4/input_data/OCCAM_p5degree.nc   
                              --topog_field TOPO --scale_factor -1                       
                                                                                         
   2. Generate 'rectangular_basin' topography (with uniform topography 200 meters).      
   > make_topog --mosaic mosaic.nc --topog_type  rectangular_basin            
                           --basin_depth 200                                             
        

```

</p>
</details>


<details><summary>ncdump details</summary>
<p>


```
[enhuil@tigressdata2: INPUT]$ ncdump -h ocean_topog.nc
netcdf ocean_topog {
dimensions:
	ny = 576 ;
	nx = 720 ;
	nEdits = 1080 ;
	ntiles = 1 ;
variables:
	double depth(ny, nx) ;
		depth:units = "meters" ;
		depth:standard_name = "topographic depth at T-cell centers" ;
	int iEdit(nEdits) ;
		iEdit:long_name = "i-index of edited data" ;
	int jEdit(nEdits) ;
		jEdit:long_name = "j-index of edited data" ;
	double std(ny, nx) ;
		std:units = "meters" ;
	float zEdit(nEdits) ;
		zEdit:long_name = "Original value of edited data" ;
		zEdit:units = "meters" ;
	float h2(ny, nx) ;
		h2:units = "m^2" ;
		h2:standard_name = "Variance of sub-grid scale topography" ;
}
```

</p>
</details>

## tidal_amplitude.nc

<details><summary>ncdump details</summary>
<p>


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

</p>
</details>

## ocean_mosaic.nc

<details><summary>ncdump details</summary>
<p>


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

</p>
</details>
  

## obc.nc

<details><summary>ncdump details</summary>
<p>


```
[enhuil@tigressdata2: output_woa13]$ ncdump -h all_indianocean_obc_woa13.nc
netcdf all_indianocean_obc_woa13 {
dimensions:
	nx_segment_001 = 857 ;
	ny_segment_001 = 1 ;
	nx_segment_002 = 857 ;
	ny_segment_002 = 1 ;
	nx_segment_003 = 1 ;
	ny_segment_003 = 513 ;
	nz_segment_002_temp = 57 ;
	nz_segment_001_temp = 57 ;
	nz_segment_003_temp = 57 ;
	nz_segment_002_salt = 57 ;
	nz_segment_001_salt = 57 ;
	nz_segment_003_salt = 57 ;
	nz_segment_002_u = 57 ;
	nz_segment_002_v = 57 ;
	nz_segment_001_u = 57 ;
	nz_segment_001_v = 57 ;
	nz_segment_003_u = 57 ;
	nz_segment_003_v = 57 ;
	time = UNLIMITED ; // (12 currently)
variables:
	int nx_segment_001(nx_segment_001) ;
		nx_segment_001:cartesian_axis = "X" ;
	int ny_segment_001(ny_segment_001) ;
		ny_segment_001:cartesian_axis = "Y" ;
	int nx_segment_002(nx_segment_002) ;
		nx_segment_002:cartesian_axis = "X" ;
	int ny_segment_002(ny_segment_002) ;
		ny_segment_002:cartesian_axis = "Y" ;
	int nx_segment_003(nx_segment_003) ;
		nx_segment_003:cartesian_axis = "X" ;
	int ny_segment_003(ny_segment_003) ;
		ny_segment_003:cartesian_axis = "Y" ;
	int nz_segment_002_temp(nz_segment_002_temp) ;
		nz_segment_002_temp:cartesian_axis = "Z" ;
	int nz_segment_001_temp(nz_segment_001_temp) ;
		nz_segment_001_temp:cartesian_axis = "Z" ;
	int nz_segment_003_temp(nz_segment_003_temp) ;
		nz_segment_003_temp:cartesian_axis = "Z" ;
	int nz_segment_002_salt(nz_segment_002_salt) ;
		nz_segment_002_salt:cartesian_axis = "Z" ;
	int nz_segment_001_salt(nz_segment_001_salt) ;
		nz_segment_001_salt:cartesian_axis = "Z" ;
	int nz_segment_003_salt(nz_segment_003_salt) ;
		nz_segment_003_salt:cartesian_axis = "Z" ;
	int nz_segment_002_u(nz_segment_002_u) ;
		nz_segment_002_u:cartesian_axis = "Z" ;
	int nz_segment_002_v(nz_segment_002_v) ;
		nz_segment_002_v:cartesian_axis = "Z" ;
	int nz_segment_001_u(nz_segment_001_u) ;
		nz_segment_001_u:cartesian_axis = "Z" ;
	int nz_segment_001_v(nz_segment_001_v) ;
		nz_segment_001_v:cartesian_axis = "Z" ;
	int nz_segment_003_u(nz_segment_003_u) ;
		nz_segment_003_u:cartesian_axis = "Z" ;
	int nz_segment_003_v(nz_segment_003_v) ;
		nz_segment_003_v:cartesian_axis = "Z" ;
	double time(time) ;
		time:units = "days since 1900-01-01" ;
		time:calendar = "gregorian" ;
	double lon_segment_001(ny_segment_001, nx_segment_001) ;
	double lat_segment_001(ny_segment_001, nx_segment_001) ;
	double ilist_segment_001(ny_segment_001, nx_segment_001) ;
		ilist_segment_001:orientation = 0 ;
	double jlist_segment_001(ny_segment_001, nx_segment_001) ;
		jlist_segment_001:orientation = 0 ;
	double lon_segment_002(ny_segment_002, nx_segment_002) ;
	double lat_segment_002(ny_segment_002, nx_segment_002) ;
	double ilist_segment_002(ny_segment_002, nx_segment_002) ;
		ilist_segment_002:orientation = 0 ;
	double jlist_segment_002(ny_segment_002, nx_segment_002) ;
		jlist_segment_002:orientation = 0 ;
	double lon_segment_003(ny_segment_003, nx_segment_003) ;
	double lat_segment_003(ny_segment_003, nx_segment_003) ;
	double ilist_segment_003(ny_segment_003, nx_segment_003) ;
		ilist_segment_003:orientation = 1 ;
	double jlist_segment_003(ny_segment_003, nx_segment_003) ;
		jlist_segment_003:orientation = 1 ;
	double temp_segment_002(time, nz_segment_002_temp, ny_segment_002, nx_segment_002) ;
	double vc_temp_segment_002(time, nz_segment_002_temp, ny_segment_002, nx_segment_002) ;
	double dz_temp_segment_002(time, nz_segment_002_temp, ny_segment_002, nx_segment_002) ;
	double temp_segment_001(time, nz_segment_001_temp, ny_segment_001, nx_segment_001) ;
	double vc_temp_segment_001(time, nz_segment_001_temp, ny_segment_001, nx_segment_001) ;
	double dz_temp_segment_001(time, nz_segment_001_temp, ny_segment_001, nx_segment_001) ;
	double temp_segment_003(time, nz_segment_003_temp, ny_segment_003, nx_segment_003) ;
	double vc_temp_segment_003(time, nz_segment_003_temp, ny_segment_003, nx_segment_003) ;
	double dz_temp_segment_003(time, nz_segment_003_temp, ny_segment_003, nx_segment_003) ;
	double salt_segment_002(time, nz_segment_002_salt, ny_segment_002, nx_segment_002) ;
	double vc_salt_segment_002(time, nz_segment_002_salt, ny_segment_002, nx_segment_002) ;
	double dz_salt_segment_002(time, nz_segment_002_salt, ny_segment_002, nx_segment_002) ;
	double salt_segment_001(time, nz_segment_001_salt, ny_segment_001, nx_segment_001) ;
	double vc_salt_segment_001(time, nz_segment_001_salt, ny_segment_001, nx_segment_001) ;
	double dz_salt_segment_001(time, nz_segment_001_salt, ny_segment_001, nx_segment_001) ;
	double salt_segment_003(time, nz_segment_003_salt, ny_segment_003, nx_segment_003) ;
	double vc_salt_segment_003(time, nz_segment_003_salt, ny_segment_003, nx_segment_003) ;
	double dz_salt_segment_003(time, nz_segment_003_salt, ny_segment_003, nx_segment_003) ;
	double zeta_segment_002(time, ny_segment_002, nx_segment_002) ;
	double zeta_segment_001(time, ny_segment_001, nx_segment_001) ;
	double zeta_segment_003(time, ny_segment_003, nx_segment_003) ;
	double u_segment_002(time, nz_segment_002_u, ny_segment_002, nx_segment_002) ;
	double v_segment_002(time, nz_segment_002_v, ny_segment_002, nx_segment_002) ;
	double vc_u_segment_002(time, nz_segment_002_u, ny_segment_002, nx_segment_002) ;
	double vc_v_segment_002(time, nz_segment_002_v, ny_segment_002, nx_segment_002) ;
	double dz_u_segment_002(time, nz_segment_002_u, ny_segment_002, nx_segment_002) ;
	double dz_v_segment_002(time, nz_segment_002_v, ny_segment_002, nx_segment_002) ;
	double u_segment_001(time, nz_segment_001_u, ny_segment_001, nx_segment_001) ;
	double v_segment_001(time, nz_segment_001_v, ny_segment_001, nx_segment_001) ;
	double vc_u_segment_001(time, nz_segment_001_u, ny_segment_001, nx_segment_001) ;
	double vc_v_segment_001(time, nz_segment_001_v, ny_segment_001, nx_segment_001) ;
	double dz_u_segment_001(time, nz_segment_001_u, ny_segment_001, nx_segment_001) ;
	double dz_v_segment_001(time, nz_segment_001_v, ny_segment_001, nx_segment_001) ;
	double u_segment_003(time, nz_segment_003_u, ny_segment_003, nx_segment_003) ;
	double v_segment_003(time, nz_segment_003_v, ny_segment_003, nx_segment_003) ;
	double vc_u_segment_003(time, nz_segment_003_u, ny_segment_003, nx_segment_003) ;
	double vc_v_segment_003(time, nz_segment_003_v, ny_segment_003, nx_segment_003) ;
	double dz_u_segment_003(time, nz_segment_003_u, ny_segment_003, nx_segment_003) ;
	double dz_v_segment_003(time, nz_segment_003_v, ny_segment_003, nx_segment_003) ;

// global attributes:
		:description = "" ;
		:history = "Tue Mar 12 17:03:00 2019: ncrcat indianocean_obc_woa13_m01.nc indianocean_obc_woa13_m02.nc indianocean_obc_woa13_m03.nc indianocean_obc_woa13_m04.nc indianocean_obc_woa13_m05.nc indianocean_obc_woa13_m06.nc indianocean_obc_woa13_m07.nc indianocean_obc_woa13_m08.nc indianocean_obc_woa13_m09.nc indianocean_obc_woa13_m10.nc indianocean_obc_woa13_m11.nc indianocean_obc_woa13_m12.nc all_indianocean_obc_woa13.nc" ;
		:NCO = "\"4.5.4\"" ;
		:nco_openmp_thread_number = 1 ;
}
```

</p>
</details>
