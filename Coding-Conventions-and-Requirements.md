###  Library versions
For this project, the required packages are:
* Scikit-learn: 0.13.1
* Matplotlib:   1.2.1
* cPickle:      1.71
* Numpy:        1.7.1
* Scipy:        0.12.0
Running the script show_versions.py will display your currently installed versions.

### Importing Conventions
We use the following conventions for importing packages
```python
     import numpy as np
     import matplotlib.pyplot as plt
     import cPickle as pickle
```
###  Pickling
All pickled objects are in a pair, stored in a .pkl file.
The pair contains the object as the first object, and a description (of type string) as the second.
For example:

```python
desc = "A 2-dimensional, (n x 3) array of building information.\
        The first column contains the name of the building (string).\
        The second column is the zip+4, stored as an (int, int) pair.\
        The third column is the square footage (float)."

foutn = "all_my_buildings.pkl"
pickle.dump((my_data, desc), open(foutn, "wb"))
```
This allows data and description to be loaded via:
```python
data, desc = pickle.load(open("all_my_buildings.pkl"))
```
or the data to be loaded alone as
```python
data, = pickle.load(open("all_my_buildings.pkl"))
```

### Building Records
A "Building Record" is a dictionary with the following keys:
* "bid": the building unique identifier. (string)
* "sic": the SIC (Standard Industrial Classification) code.(int)
* "desc": A description of the building's type, for example "Refrigerated Warehouse." (string)
* "v_desc": A verbose description of the specific building, e.g., "The clock tower on 4th and Main." (string)
* "times": The time stamps for which we have data for this building.
           Each entry is a Unix timestamp (number of seconds since epoch) in the UTC timezone.  (1-dimensional array of floats)
* "temps": The temperatures in degrees Fahrenheit, in the same order as Times. (1-dimensional array of floats)
* "kwhs": The energy consumption (in kwh) of the building, in the same order as Times.

For example for a building record br, at time br["times"][15], the temperature was br["temps"][15] and the energy usage was br["kwhs"][15].

As new data arrives, new keys will be added. 
