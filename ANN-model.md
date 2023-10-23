
# Feature Creation

1. Annular mean of RH,VORT,SST and Pressure
2. Calculation of Coriolis parameter
3. DIST2LAND from IBTRACKS


# Preprocessing

```python
scalerx = MinMaxScaler()
scalery = MinMaxScaler()


scalery.fit(dataset['USA_WIND'].values.reshape(-1,1))


df_scaled = pd.DataFrame(scalerx.fit_transform(dataset),columns=dataset.columns)





df_scaled['SID'] = dataset_ori['SID']


req_cols = ['SID','lead','pres_mean','sst_mean','rh_data',
                        'vo_data','cor_param',
                        'pers','USA_WIND']
n_data = df_scaled[req_cols].dropna(how='any',axis=0)

unique_sids = n_data['SID'].unique()

train_sids, test_sids = train_test_split(unique_sids,test_size=0.2,random_state=1)

train_data = n_data[n_data['SID'].isin(train_sids)]

test_data = n_data[n_data['SID'].isin(test_sids)]



X_train = train_data.drop(['USA_WIND','SID'],axis=1).values

y_train = train_data['USA_WIND'].values


X_test = test_data.drop(['USA_WIND','SID'],axis=1).values
y_test = test_data['USA_WIND'].values


```

# Model 

```python
def set_model():
    model = tf.keras.Sequential()
    model.add(tf.keras.layers.Dense(1024,input_shape=(7,),activation='relu'))
    
    model.add(tf.keras.layers.Dense(512, activation='relu'))

    model.add(tf.keras.layers.Dropout(0.2))
    model.add(tf.keras.layers.Dense(256, activation='relu'))

    model.add(tf.keras.layers.Dense(128, activation='relu'))
    model.add(tf.keras.layers.Dense(1, activation='relu'))
    return model

model = set_model()
# Compile the model

opt = tf.keras.optimizers.SGD(0.1, momentum=0.9)

model.compile(loss='mae', optimizer='adam',metrics=['accuracy'])
callback = tf.keras.callbacks.EarlyStopping(monitor='loss',patience=20)
```