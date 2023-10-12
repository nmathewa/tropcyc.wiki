```python

def angular_average(var_dset,lat,lon,vertical=False):
    latmin = int(lat) - 10
    latmax = int(lat) + 10
    lonmin = int(lon) - 10
    lonmax = int(lon) + 10
    center = (lat,lon)
    
    
    lats = np.arange(latmin,latmax,0.25)
    lons = np.arange(lonmin,lonmax,0.25)
    
    #print(len(lats))
    #print(len(lons))
    
    lat_mesh,lon_mesh = np.meshgrid(lats,lons)

    radius = 1000
    
    distances = np.sqrt((center[0] - lat_mesh)**2 + (center[1] - lon_mesh)**2)
    
    n_distance = distances * 111

    #print(distances.shape)
    
    dist_cond = n_distance <= radius
    
    cond_array = xr.DataArray(dist_cond,dims=['latitude','longitude'])

    if vertical == True:
        var_dset_sub = var_dset.sel(latitude=lats,longitude=lons,method='nearest').mean(dim='level')
    elif vertical == False:
        var_dset_sub = var_dset.sel(latitude=lats,longitude=lons,method='nearest')
        
        
    masked_var_data = var_dset_sub.where(cond_array)
    
    annul_mean = masked_var_data.mean()
    
    return annul_mean

```