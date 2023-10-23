## Annular Average estimation

[#5 Issue](../issues/5)

```python
def angular_average(var_dset,lat,lon,radius=1000,test=False):
    if isinstance(var_dset,float):
        return var_dset
    
    else :
        latmin = int(lat) - 10
        latmax = int(lat) + 10
        lonmin = int(lon) - 10
        lonmax = int(lon) + 10
        center = (lat,lon)
    
    
        lats = np.arange(latmin,latmax,1)
        lons = np.arange(lonmin,lonmax,1)
    
        #print(len(lats))
        #print(len(lons))
    
        lat_mesh,lon_mesh = np.meshgrid(lats,lons)

        #radius = 1000
        radius = radius
    
        distances = np.sqrt((center[0] - lat_mesh)**2 + (center[1] - lon_mesh)**2)
    
        n_distance = distances * 111

        #print(distances.shape)
    
        dist_cond = n_distance <= radius
    
        cond_array = xr.DataArray(dist_cond,dims=['latitude','longitude'])


        var_dset_sub = var_dset.sel(latitude=lats,longitude=lons,method='nearest')
        
        
        masked_var_data = var_dset_sub.where(cond_array)
    
        annul_mean = masked_var_data.mean()
        
        if test:
            return masked_var_data,annul_mean
        else :
            return annul_mean 
```


## Annular image of variables


