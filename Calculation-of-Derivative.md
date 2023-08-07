# General Information 
This section will explain how to calculated numerical derivatives from a folder with fchk files or from a a file with data presented in .csv extension.

# Running the file

To calculate the derivatives we will need to create an input file, and run it by one of the following ways:

<details> 
<summary><b>Running the file</b></summary>

<br> **From The command line**
```bash
$ python -u "/Users/petru/Documents/filename.py" path/to/file
```

Or **from Python itself** <br>
Entering into Python:
```console
$ python
```
When in Python, type the following:
```python
>>>import numpy as np 
>>>import donostia_girona as dg 
>>>path = "path/to/your/file" 
>>>read_calc_deriv_file(path)
```
To exit Python type:
```python 
>>>exit()
```
</details>

<details> 
<summary><b>Example of the input file</b></summary> 

```
keywords: var(x=(1,10,1)=int) read_data(delimiter=",", header)

@/Users/petrumilev/Documents/Files/data.csv

Derivative(Order=1,up=4,down=3,points=3,step=x)
Derivative(Order=2,up=4,down=3,points=3,step=5)
Derivative(order=3,up=4,down=3,points=5,step=x)

path_to_save=/Users/petru/Documents/Files/test.csv
```

</details>

# Keywords 

Keywords will be specified at the beginning of the file after the "keywords: " string. 
<br>Keywords will be indicated in the following format keyword(option1, option2, ...).
<br>Keywords can be indicated on different lines, but no space between lines is available. The file will read keyword until the first space between lines is met. 