Postprocessing part for calculations and visualizations for model score 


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
