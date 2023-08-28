# Installing Python 

First of all, to use this code, the Python needs to be installed. <br> 
Python can be installed either from [Python](https://www.python.org/) website, [Conda](https://docs.conda.io/en/latest/) package manager, or [Anaconda](https://www.anaconda.com/) package manager. Using Anaconda is recommended as it has all the needed packages (i.e., numpy, jupyter notebook, matplotlib and many others), (but it is not as light as pure python). In case of using pure Python, installation of NumPy, SciPy, matplotlib, pandas, and jupyter notebook will be required. <b> Attention !!! </b>, when asked during the installation, check the box for  adding Python to the PATH. 
<br> <br> 
To check that installation was successful, in terminal (for Linux/MacOS) or PowerShell (Windows), type:

```terminal 
$ python --version 
```
By using ```pip list``` you can check the list of installed packages. If a package is missing, it can be installed by ```pip install numpy```, or any other package. Also, the reader is encouraged to read more on internet about different types of installing packages, and creation of Python environments. The [Numpy](https://numpy.org/install/) website can be a good start. 

<details>
<summary> <b> Attention !!! </b> </summary>
The use of Linux/MacOS is recommended. All the code was tested on Linux systems. It should work perfectly on Windows systems, but it is possible to have some errors because of differences in how paths are being indicated. If there are any errors, please contact the author. 
</details> 


<details>
<summary> <b> Using this code on HPC </b> </summary> 

To run this code on HPC, you need to ensure that Python of version 3 is installed at the HPC. 
If this is installed, usually python module can be loaded by the following command:

```terminal
module load Python
```

But, for more details please read documentation of your HPC. Also, it is recommended to avoid using this code on login nodes.

</details> 

# Running the code
## Running from a single file. 

Once the Python is installed, to run this code from a single file. The reader can download the [single_file_run.py](https://github.com/Petru-Milev/Girona_Donostia/blob/main/single_file_run.py) from the repository. Then, this file can be run from Terminal/PowerShell from any folder on your system. 

```Bash Shell
python "single_file_run.py" "derivative" "/Users/petru/Documents/file_derivative.txt"
```

or 

```ZSH Shell
python "single_file_run.py" "create_input" "/Users/petru/Documents/file_input.txt"
```

<br> 

Always start with the keyword python. <br>
On second position we put the name of the python file. <br>
On the third position we put the type of activity we want to perform ```"create_input"``` if we create Gaussian input files, from the input file, or ```derivative``` if we calculate derivatives from the input file. (Creation of input files is discussed on the respective wiki pages) <br> 
On the fourth position we put the absolute path to the file which we want to read. 
All file names and types of calculations are submitted in double commas (""). 

## Running from Python 

First we need to install the package:

```terminal
$ python pip install girona_donostia
```

and then it can be used directly from Python or Jupyter Notebook 

```python
import numpy as np
import girona_donostia as gd

path_to_input_create_files = "path_to_file"                       #Absolute path to file 
path_to_input_calculate_derivatives = "path_to_file"              #Absolute path to file

gd.read_input_file(path_to_input_create_files)                    #Function which is creating Gaussian Input Files from the input file
gd.read_calc_deriv_file(path_to_input_calculate_derivative)       #Function which is calculating derivatives from the input file
``` 
