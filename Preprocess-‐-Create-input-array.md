This section for creating the input array X and Y 

# Preprocessing Ibtracks

### Read data
```python

# read the filtered data
ib_data = pd.read_csv(main_dir+'final_filtered_storms1980.csv').dropna(how='any',axis=1)


ib_data_tracks = ib_data[['SID','datetime','LAT','LON','USA_WIND','DIST2LAND']]

```
< img src="https://github.com/user-attachments/assets/4bffa774-8e69-4ac8-b261-93d6019957b9" width="100")
