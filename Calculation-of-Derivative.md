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
<br> <br> In the following is presented the list of keywords: 

|Keyword Name | Options | General <br> Description |
|-------------|--------|-------------|
|extract_from_folder()| directions=(X,Y,Z)| The following keywords will extract field, energy, dipole moment, polarizability, and hyperpolarizability from all fchk files in the specified folder. <br> By default, it will show only, X, Y, Z, XX, YY, ZZ, XXX, YYY, ZZZ components. But it is possible to specify to extract only one direction, and some specific component from the fchk file. <br> For example, the option directions=(Z, YZ), will extract, the Z, ZZ, ZZZ and YZ components from fchk files. <br> All the components are listed here: https://gaussian.com/polar/ |
|read_data()| delimiter=",", header, skiprows | The following keyword will read data from a .csv or .txt file <br> <b> Delimiter </b> option will specify which separator to use when extracting the data from a folder. By default it is a comma ",". <br>  <b> Header </b> keyword will tell the file that the file has name of the columns as the first line, and it will record the names of the columns, and will skip the first line for reading the number. <br>  <b> Skiprows </b> keywords will skip the first *skiprows* lines in the file. By default it is 0. |
|var| x=(start,finish,step)=int| This keyword will specify (so far) only one variable over which we can iterate. Before the first "=" we specify the name of the variable, in the middle we specify the range over which this variable will iterate. (!!!) Attention (!!!), the right boundary in the interval, will not be included. For example (0, 10, 2) will generate the following range : [0, 2, 4, 6, 8]. Ten is non included in this range. After the second equal sign, we indicate the type of variable. So far only int and float types are added. 