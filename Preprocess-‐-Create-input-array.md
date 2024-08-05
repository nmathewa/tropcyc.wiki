This section for creating the input array X and Y 

# Preprocessing Ibtracks

### Read data
```python

# read the filtered data

dft = pd.read_csv('ibtracs.NA.list.v04r00.csv',keep_default_na=False)


```
<img src="https://github.com/user-attachments/assets/4bffa774-8e69-4ac8-b261-93d6019957b9" width="500">


### Filter through NA basin 

```python
n_dft['datetime'] = pd.to_datetime(n_dft['ISO_TIME'],format='%Y-%m-%d %H:%M:%S')

year_mask = (n_dft['datetime'] > '1980-1-1') & (n_dft['datetime'] <= '2023-12-31')
period_new = n_dft[year_mask][n_dft['BASIN'] == 'NA']


def only_na_basin(df):
    lon_wise = df.sort_values(by='datetime')
    
    if lon_wise['LON'].iloc[0] > -55:
        return df
    
    else:
        return None
    

only_neatlantic = period_new.groupby('SID').apply(only_na_basin).reset_index(drop=True)

```

