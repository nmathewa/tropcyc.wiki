The postprocessing part for calculations and visualizations for model score 


# MAE epochs vs loss 

```python 
def plot_model_hist(model,test=False):

    """
    Will plot the model history for the loss and accuracy
    """
    fig,ax = plt.subplots()
    # calling the keras history object to get the loss and accuracy
    ax.plot(model.history.history['loss'],label='loss',linewidth=5)
    ax.set_title('Loss (MAE)',fontsize=30)
    ax.set_ylabel('Loss',fontsize=30)
    ax.set_xlabel('Epochs',fontsize=30)
    ax.tick_params(axis='both', which='major', labelsize=25)

    
    
    return fig,ax 
```
![image](https://github.com/nmathewa/tropcyc/assets/66082244/be3d7290-06d7-4997-af85-7a8f6d9625a1)


# Observed vs Predicted 

```python 
test = pd.DataFrame(new_targets,columns=['predicted'])
test['true'] = y_test

test.corr()


fig,ax = plt.subplots(figsize=(12,12))
sbs.regplot(test,x='predicted',y='true',ax=ax)


import numpy as np
mae_mean = abs(test['true'] - test['predicted'])
import scipy as sp

r,p = sp.stats.pearsonr(test['predicted'], test['true'])

ax.text(.9, 0.05, 'r={:.2f}'.format(r),
            transform=ax.transAxes,fontsize=20)

ax.set_ylabel('Observed wind speeds (kt)',fontsize=30)
ax.set_xlabel('Predicted wind speeds (kt)',fontsize=30)
ax.tick_params(axis='both', which='major', labelsize=25)

```

![image](https://github.com/nmathewa/tropcyc/assets/66082244/4c6b2b18-3ce7-496d-b0d7-ea66c8df8631)

