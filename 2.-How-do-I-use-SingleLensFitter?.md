
Lets assume that you have two ascii data files, each from a different telescope, and each consisting of 3 columns: epoch of observation, difference flux, uncertainty in difference flux. To load this into python and fit a model, you do something like:

```
import numpy as np
import SingleLensFitter

d1 = np.loadtxt("site1_data.dat")
d2 = np.loadtxt("site2_data.dat")

# SingleLensFitter requires data to be stored in a dictionary of tuples
data = {}
data['site1'] = (d1[:,0],d1[:,1],d1[:,2])
data['site2'] = (d2[:,0],d2[:,1],d2[:,2])

# Create a SingleLensFitter instance
fitter = SingleLensFitter(data)

# Set an initial guess for u_0, t_0, t_E
fitter.initial_parameters = [0.1, 7200, 5.0]

# Run the fitter
fitter.fit()
```





