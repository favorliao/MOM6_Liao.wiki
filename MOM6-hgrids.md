hgrid file include all the rho, psi, u, v, dx, dy, area information.
The relationship is described here [https://gist.github.com/adcroft/c1e207024fe1189b43dddc5f1fe7dd6c](https://gist.github.com/adcroft/c1e207024fe1189b43dddc5f1fe7dd6c)

Another one is here. This change ROMS grid to MOM6 hgrid
```
lon[::2,::2] = nc.variables['lon_psi'][:,:] # Cell corners
lon[1::2,1::2] = nc.variables['lon_rho'][1:-1,1:-1] # Cell centers (drop outside row and column)
lon[1::2,::2] = nc.variables['lon_u'][1:-1,:] # U-points (drop outside row)
lon[::2,1::2] = nc.variables['lon_v'][:,1:-1] # V-points (drop outside column)
lat[::2,::2] = nc.variables['lat_psi'][:,:] # Cell corners
lat[1::2,1::2] = nc.variables['lat_rho'][1:-1,1:-1] # Cell centers (drop outside row and column)
lat[1::2,::2] = nc.variables['lat_u'][1:-1,:] # U-points (drop outside row)
lat[::2,1::2] = nc.variables['lat_v'][:,1:-1] # V-points (drop outside column)
```
[https://github.com/ESMG/ESMG-configs/blob/dev/esmg/CCS1/preprocessing/CreateFMSgridTopo.py](https://github.com/ESMG/ESMG-configs/blob/dev/esmg/CCS1/preprocessing/CreateFMSgridTopo.py)
![fig to show the rho psi u v in the hgrid](https://drive.google.com/file/d/1kOza7LiWnEhZ0h8MiwsdFQnz-DqMAZ-u/view?usp=sharing)

