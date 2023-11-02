# Preprocess Ibrtracs

```python
import os
os.chdir('..')

from process_ib import ib_processor


filename = '/home/nmathewa/main/GIT/tropcyc/atlantic_exps/Datasets/ibtracs.NA.list.v04r00.csv'


ib_proc = ib_processor(csv_loc=filename)

fil_dft = ib_proc.filter_data()

all_dft = ib_proc.compute_cols(data=fil_dft)


```

![image](https://github.com/nmathewa/tropcyc/assets/66082244/1c8b45c8-ee9b-47ee-9a95-857a1136cd8e)
