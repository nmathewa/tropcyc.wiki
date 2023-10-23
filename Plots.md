# Trajectory Plots 

[# Issue 4](../Issues/4)

![image](https://github.com/nmathewa/tropcyc/assets/66082244/c8a8893c-ea79-4b59-8fba-8b0e51b2d5f4)

### Code 

```python
def plot_map():
    
    fig,ax = plt.subplots(figsize=(20,10),subplot_kw={"projection": ccrs.PlateCarree()})
    
    ax.add_feature(cfeature.COASTLINE)
    ax.add_feature(cfeature.BORDERS)


    ax.coastlines()
    
    ax.add_feature(cfeature.LAND)
    ax.add_feature(cfeature.OCEAN)
    
    gl = ax.gridlines(crs=ccrs.PlateCarree(), draw_labels=True,
                  linewidth=2, color='black', alpha=0.1, linestyle='--')
    ax.set_extent([-100, 30, 0, 80], crs=ccrs.PlateCarree())
    gl.xlabel_style = {'size': 15}
    gl.ylabel_style = {'size': 15}
    #data.plot(ax=ax,transform=ccrs.PlateCarree())

    return fig,ax
```