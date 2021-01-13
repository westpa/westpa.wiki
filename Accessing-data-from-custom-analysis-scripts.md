# Outline
### Accessing data from west.h5
* Visualize h5 file with HDFView
    * Identify desired data/directory to extract (e.g. aux, weights, pcoord)
* Data can be extracted and plotted in python with h5py   
``` Python
import h5py

f = h5py.File('west.h5', mode='r')

# path to pcoord array of iteration 1
string = 'iterations/iter_' + str(1).zfill(8) + '/pcoord'

# return only HDF5 dataset from string path
h5_data = f[string]

# convert to more interpretable format (e.g. list, ndarray, DataFrame)
data = list(h5_data[])
```

### Working with data for a single trajectory
* 
*
*

### Another case ???
*
*
*