
# 1 . SST  (Sea Surface Temperature)

  It is the temperature of sea surface at the the time of observation (3 hourly) , usually it is calculated over the region around the center of circulation (excluding the land points). Either averaged over a circular area or at that point 

> If averaged over a area we have the information from all the region below the cyclone 


$$ Area = \pi r^2 $$


$$ t = \cases{} $$


where r is the threshold based on on fixed region around the cyclone. 



# 2. Mid troposphere Humidity (MDTH)

The 500 Hpa RH


# 3. low level vorticity (LLV) 


The 850 Hpa vorticity is calcualated 

# 4. Maximum Potential Intensity (MPI)

$$ v_p^2 = \frac{C_k}{C_d} \frac{T_s - T_o}{T_o} \Delta k $$

https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwir2tDU8-aBAxVvQjABHWTjDBcQFnoECA8QAQ&url=https%3A%2F%2Fgmd.copernicus.org%2Farticles%2F14%2F2351%2F2021%2F&usg=AOvVaw01BW2RrZWeQld7DpqGv45r&opi=89978449

# 5. Surface Pressure (SPH)

# 6. Distance from land (DLAND)

This is a direct observed quanitity in IBTRACKS


# 7. Initial intensity change (INITW) 

This should be calculated from the IBTRACKS, and either a varying index or a single value over 12 or 24 hours

# 8. Vertical wind shear (VWSH)

Method : Using the ERA5 gridded u and v AMV components are averaged over an upper layer (150, 200, 250, and 300 hPa) and a lower layer (700, 775, 850, and 925 hPa). The difference in these averaged components is used to compute the speed shear between the upper and lower layers. 

The presence/lack of atmospheric wind shear is vital to hindering/supporting TC development. A low shear environment is favorable for tropical cyclone development, while a high shear environment will deter a immature TC region from (further) developing or destroy an already mature TC. Shear values below 20 kts (10 m/s) are considered low enough for tropical cyclogenesis. 


$$ U_{shear} =  Mean[{(u_{upper}) - (u_{lower})}] $$

$$ V_{shear} =  Mean[{(v_{upper}) - (v_{lower})}] $$

$$ shear =  \sqrt{(U_{shear})^{2} + (V_{shear})^{2}} $$
