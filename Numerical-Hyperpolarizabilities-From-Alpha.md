# Hyperpolarizabilities Module

This module contains functions for extracting and calculating hyperpolarizabilities and related quantities from ORCA and Gaussian. Below are the descriptions of the functions available in this module:

From ORCA it can generate files to compute alpha at different fields, 

## Functions

### `generate_input_files(file_name, path_output, points, h, derivative_type)`
Generates input files for calculating hyperpolarizabilities using different derivative types.

**Inputs:**
- `path_input` (str): Path to the template input file in which fields will be changed. The displacements will be done to the field specified in the template files.. 
- `path_output` (str): Path to the directory where the generated files will be saved. If none is provided, it will be saved to the folder where the python file is. 
- `points` (int): Number of points for romberg or central difference calculations. For romberg it is the number of points in one direction (i.e., if points = 7, then it will be 7 points in the positive direction, 7 in the negative direction + 0 0 0 field, i.e., 2*points + 1 points.), for central difference it is the total number of points.  
- `h` (float): Step size for finite difference calculations. Do not need to specify this for Romberg. 
- `derivative_type` (str): Type of derivative to use ('romberg' or 'central_diff').

**Outputs:**
- None. This function generates files in the specified output directory.

**Example:**
```python
generate_input_files('calculation', '/path/to/output', 5, 0.01, 'central_diff')```

