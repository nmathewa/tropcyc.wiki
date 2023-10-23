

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