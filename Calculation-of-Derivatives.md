# General Information 
This section will explain how use this program to calculate numerical derivatives from a folder with fchk files or from a a file with data presented in .csv extension.

# Running the file

To calculate the derivatives we will need to create an input file, and run it by one of the following ways:

<details> 
<summary><b>Running the file</b></summary>

<br> **From The command line**
```bash
$ python -u "/Users/petru/Documents/filename.py" "derivative" "absolute/path/to/file"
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
(But, it is not yet implemented as a library.)<br>

More detailed information on how to run the script can be found in the following section [Installing of Python and Usage of the Code](https://github.com/Petru-Milev/Girona_Donostia/wiki/Installing-of-Python-and-Usage-of-the-Code#installing-python)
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

# Structure of the file 

An example of the file is presented above. <br>  
There are 4 main parts of the file: <br> 
1. Keyword Section 
2. Path from where to read the file/folder (@) 
3. Part where we show which derivatives we want to compute 
4. Path where to save the file 
<br> 

## <b> 1. Keyword Section </b>

The file starts with no blank lines. <br> 
After the ```keywords: ``` string. We write all the needed keywords in the following format ```keywords: keyword1(option1=(), option2=()), keyword2(option1=(), option2=(), ...)```

<details>
<summary> <b> Attention </b> </summary>

Usually all the options of the keywords are separated by commas without spaces. For example, 
```var(x=(1,16,1)=int), extract_from_folder(directions=(Z,XZ))```

(!) The only exception is the read_data() keyword, where we separate keywords by ", " (comma followed by a space). An example is ```read_data(delimiter=",", skiprows)```
This is because we might be using comma as a delimiter, and therefore the the algorithm might be giving an error if we use just a comma to separate the words. 

</details> 

<details> 
<summary> <b> Example of declaration of keywords </b> </summary>

```
keywords: var(x=(1,16,1)=int)
extract_from_folder(directions=(Z,XZ))
```
</details> 

The keyword section ends with a blank line. <br> 

List of all keywords is provided in the <b> Keywords </b> section below. 


## <b> 2. Reading the folder/file </b> 

The file/folder will be indicated after the "@" sign. The program will look for this sign. <br> 
The absolute path, written in one single line is to be provided. 

<details> 
<summary> <b> Example </b> </summary> 

```
@/Users/petru/Documents/data/m062x_c_ultrafine
```

</details> 

## <b> 3. Specifying derivatives to be calculated </b> 

The way in which derivatives are calculated will be described in a section further. 

All the lines which are related to the derivative calculation start with the ```Derivative()``` keyword. <br>

<details> 
<summary> <b> All possible options </b> </summary> 

For each option an integer number is expected. <br> 

<b> order </b> - Indicated the order of the derivative. Possible options so far are 1, 2, 3. <br> 
<b> up </b> - This shows the <b> number of the column </b>, values of which are to be used as the value of the function which we evaluate (i.e., the f(x) values). <br>
<b> down </b> - This shows the <b> number of the column </b>, values of which are to be used as the grid points(or stencil points).
<b> points </b> - This shows number of points to be used in the evaluation of derivative. <br>
<b> step </b> - This shows the step used between the grid points. For example step 1, for 3 points, means that we will be using the points ```(i-1, i, i+1)```. Step 2, for 3 points, means that we will be using the points, ```(i-2, i, i+2)```. Step 3, for 5 points, means that we will be using the points ```(i-6, i-3, i, i+3, i+6)``` and so on.  <br> <br> 

A variable can be declared in the keywords, and used to vary the number of points of the steps. <br>
For example, the following line: 
```
keywords: var(x=(1,16,1)=int, y=(5,10,1)=int)
extract_from_folder(directions=(Z))

...
Derivative(Order=1,up=5,down=3,points=3,step=x)
Derivative(Order=2,up=5,down=3,points=5,step=y)
```
For the first line having of derivatives: <br> 
We will calculate the first derivative, with three points, using column 5 for the function values, and column 3 as the grid. 
And we will vary the step from 1, to 15. <br>
For the second line of derivatives: <br> 
We will calculate the second derivative, with five points, using column 5 for the function values, and column 3 as the grid. 
And we will vary the step from 5 to 9. 

<b> !!! Attention !!! </b> Multiple variables can be declared, but only one variable can be using in a single line of the of the derivative calculation .

</details> 

We can specify as many lines as we need to compute different derivatives. If we desire to iterate over number of steps, or number of variables, we will use the variable for the looping. 


## <b> 4. Saving the file </b> 

To save the file with the desired name, we need to introduce the following line in the file: 

```
path_to_save=/Users/petru/Documents/Files/test_1.csv
```

If we do not include this line, the computed derivatives will be saved automatically, the name of the file, will include the time when the computing of derivatives finished. 

## <b> General comments </b> 
* Except the blank line after the keywords section, no specific order of lines is needed. All the data can be introduced in an arbitrary order. The derivatives will be computed in the order as they appear in the file. 
* Negative numbers can be used to specify the columns at the end of the file. So, column -1, will be the last column, -2,  second column from the end and so on. Numbers of columns that are not yet there, but will be added during the calculation also can be used. For example if the file has 10 columns, and we know that our calculations will add the columns 11, and 12, we can use them in our calculation. 



# Keywords 

Keywords will be specified at the beginning of the file after the "keywords: " string. 
<br>Keywords will be indicated in the following format keyword(option1, option2, ...).
<br>Keywords can be indicated on different lines, but no space between lines is available. The file will read keyword until the first space between lines is met. 
<br> <br> In the following is presented the list of keywords: 

|Keyword Name | Options | General <br> Description |
|-------------|--------|-------------|
|extract_from_folder()| directions=(X,Y,Z)| The following keywords will extract field, energy, dipole moment, polarizability, and hyperpolarizability from all fchk files in the specified folder. <br> By default, it will show only, X, Y, Z, XX, YY, ZZ, XXX, YYY, ZZZ components. But it is possible to specify to extract only one direction, and some specific component from the fchk file. <br> For example, the option directions=(Z, YZ), will extract, the Z, ZZ, ZZZ and YZ components from fchk files. <br> All the components are listed here: https://gaussian.com/polar/ |
|read_data()| delimiter=",", header, skiprows | The following keyword will read data from a .csv or .txt file <br> <b> Delimiter </b> option will specify which separator to use when extracting the data from a folder. By default it is a comma ",". All the delimiters are to be specified inside the double quotation marks "". <br>  <b> Header </b> keyword will tell the file that the file has name of the columns as the first line, and it will record the names of the columns, and will skip the first line for reading the number. <br>  <b> Skiprows </b> keywords will skip the first *skiprows* lines in the file. By default it is 0. |
|var| x=(start,finish,step)=int| This keyword will specify a list of variables over which we can iterate. Before the first "=" we specify the name of the variable, in the middle we specify the range over which this variable will iterate. (!!!) Attention (!!!), the right boundary in the interval, will not be included. For example (0, 10, 2) will generate the following range : [0, 2, 4, 6, 8]. Ten is non included in this range. After the second equal sign, we indicate the type of variable. So far only int and float types are added. 

# Examples 

A few examples are presented in the folder Examples/Derivatives/
All of them are presented with the input file for the program, a .csv input file if it is the case, and the resulting files.

<details> 
<summary> <b> Example 1. Use of extract_from_folder(), and var keywords. </b> </summary> 

<br>

<details> 
<summary> <b> Example1.txt </b></summary> 

```
keywords: var(x=(1,15,1)=int, y=(3,6,2)=int)
extract_from_folder(directions=(Z))

@/Users/petrumilev/Documents/projects_python/File_for_proj_girona_donostia/m062x_c_ultrafine/

Derivative(Order=1,up=5,down=3,points=3,step=x)
Derivative(Order=2,up=5,down=3,points=y,step=1)

path_to_save=/Users/petrumilev/Documents/projects_python/project_girona_donostia/Examples/Derivatives/Example1/Example1.csv

```

</details>


<br> 
Input: Example1.txt <br> 
Output: data_from_folder_Example1.txt, Example1.csv, Example1_WARNINGS_log.txt <br> 

This example presents an output for extracting data from fchk files in a folder, and created the following files: <br>
1. data_from_folder_Example1.txt - which contains only data from the files in the folder, for the directions specified by the user. 
2. Example1.csv - which contains data and the computed derivatives. 
3. Example1_WARNINGS_log.txt - a log file for all the warnings. So far, nothing is inside of it. 

<br>
In this example, we computed derivatives of order 1, for 3 points, at steps 1 - 14, and second derivative, for points 3 and 5, and step 1. <br> 
User can see how the variables are declared (var(x=(1,15,1)=int, y=(3,6,2)=int)), how variables are used (step=x, points=y), and in the output file (Example1.csv), numerical values of derivatives, can be found in Example1.csv file. <br> 

<br> 

Also, the keyword, "extract_from_folder", is used to extract the data from folder. The path to reading the folder is indicated after the symbol ```@```, and the path for saving the data is indicated after the string ```path_to_save=``` . 

</details>


<details> 
<summary> <b> Example 2. Use of read_data() keyword. </b> </summary> 

<br>

<details> 
<summary> <b> Example2.txt </b></summary> 

```
keywords:
read_data(delimiter=",", header)

@/Users/petrumilev/Documents/projects_python/project_girona_donostia/Examples/Derivatives/Example2/data.csv

Derivative(Order=1,up=5,down=3,points=3,step=1)
Derivative(Order=1,up=5,down=3,points=3,step=2)
Derivative(Order=1,up=5,down=3,points=3,step=3)
Derivative(Order=1,up=5,down=3,points=3,step=4)
Derivative(Order=1,up=5,down=3,points=3,step=5)
Derivative(Order=1,up=5,down=3,points=5,step=1)
Derivative(Order=1,up=5,down=3,points=5,step=2)
Derivative(Order=1,up=5,down=3,points=5,step=3)
Derivative(Order=2,up=5,down=3,points=3,step=1)
Derivative(Order=2,up=5,down=3,points=3,step=2)
Derivative(Order=2,up=5,down=3,points=3,step=3)
Derivative(Order=2,up=5,down=3,points=3,step=4)

path_to_save=/Users/petrumilev/Documents/projects_python/project_girona_donostia/Examples/Derivatives/Example2/Example2.csv
```

</details>


<br> 
Input: Example2.txt, data.csv <br> 
Output: Example2.csv, Example2_WARNINGS_log.txt <br> 

This example presents the possibility of extracting data from any desired file. <br> 
The file can be either obtained from extracting data or a file with information of user: <br>
1. data.txt - a file chosen by the user 
2. Example2.csv - which contains user data and the computed derivatives. 
3. Example2_WARNINGS_log.txt - a log file for all the warnings. So far, nothing is inside of it. 

<br>
In this example, we compute multiple different derivatives without using the variables to loop over. The reader can how to calculate multiple different derivatives. <br> 
The read_data(delimiter=",", header) keyword tell the program that it needs to read data from a file, that data is separated by comma, and that this file has a header (in further examples we will see an example of the data without a header). <br> 
Delimiter can be changed to any desired delimiter, it can be a space, a semicolon, slashes, or any separator that is used in the user's file. 

</details>

<details> 
<summary> <b> Example 3. Use of skiprows, and header. No use of var. </b> </summary> 

<br>

<details> 
<summary> <b> Example3.txt </b></summary> 

```
keywords: 
read_data(delimiter=",", skiprows=10, header)

@/Users/petrumilev/Documents/projects_python/project_girona_donostia/Examples/Derivatives/Example3/data_skiprows10.csv

Derivative(Order=1,up=5,down=3,points=3,step=1)
Derivative(Order=1,up=5,down=3,points=5,step=2)
Derivative(Order=1,up=5,down=3,points=5,step=3)
Derivative(Order=1,up=5,down=3,points=5,step=4)

path_to_save=/Users/petrumilev/Documents/projects_python/project_girona_donostia/Examples/Derivatives/Example3/Example3.csv
```

</details>

Input: Example3.txt, data_skiprows10.csv <br> 
Output: Example3.csv, Example3_WARNINGS_log.txt <br> 
<br> 
This example presents the possibility of extracting data from any desired file. <br> 
The difference from the Example 2, is the use of the ```skiprows``` keyword. The reader can check the data_skiprows10.csv file, and see that the file starts with 10 lines of text, which need to be skipped, and the data will be read after these lines. The use of ```header``` keyword, tell the program that first line after the ten text rows, is header of the part of file with data. <br>
The file can be either obtained from extracting data or a file with information of user: <br>
1. data_skiprows10.txt - a file chosen by the user 
2. Example3.csv - which contains user data and the computed derivatives. 
3. Example3_WARNINGS_log.txt - a log file for all the warnings. So far, nothing is inside of it. 

</details>

<details> 
<summary> <b> Example 4. Use of var, skiprows, and no header </b> </summary> 

<br>

<details> 
<summary> <b> Example4.txt </b></summary> 

```
keywords: var(x=(1,4,1)=int)
read_data(delimiter=",", skiprows=11)

@/Users/petrumilev/Documents/projects_python/project_girona_donostia/Examples/Derivatives/Example3/data_skiprows10.csv

Derivative(Order=1,up=5,down=3,points=3,step=x)

path_to_save=/Users/petrumilev/Documents/projects_python/project_girona_donostia/Examples/Derivatives/Example4/Example4.csv
```

</details>


<br> 
Input: Example4.txt, data_skiprows10_no_header.csv <br> 
Output: Example4.csv, Example4_WARNINGS_log.txt <br> 

<br>

This example presents the possibility of extracting data from any desired file. <br> 
The difference from the Example3, is the use of the ```skiprows``` keyword but the keyword ```header``` is not used. The reader can check the data_skiprows10.csv file, and see that the file starts with 10 lines of text, which need to be skipped, and the data will be read after these lines. The ```header``` keyword is not used, therefore the data will be read immediately after the 10 lines, and the header will be generated automatically a <br>
The file can be either obtained from extracting data or a file with information of user: <br>
1. Example4.txt - Input file
2. Example4.csv - which contains user data and the computed derivatives. 
3. Example4_WARNINGS_log.txt - a log file for all the warnings. So far, nothing is inside of it. 
4. data_skiprows10_no_header.csv - file with data 

</details>

<details> 
<summary> <b> Test Derivatives </b> </summary> 

In Examples/Derivatives/Test_Derivatives are presented values for sin, cos, and exp, functions, and their derivatives. The values of derivatives can be compared with the analytical values for the functions. 

</details> 

# Derivatives 

## Central difference derivatives 

List of implemented derivatives is presented in the following table: 

|Order | Number of Points | Steps | Formulas| 
|-------------|--------|-------------|----------|
|1|3, 5 | Any desired | For 3 points  $$f_x = \frac{{-f_{i-step} + 0 \cdot f_{i+0} + f_{i+step}}}{{2 \cdot (h \cdot step)^1}}$$ <br> For 5 points $$f_x = \frac{{1 \cdot f_{i-2 \cdot step} - 8 \cdot f_{i-step} + 0 \cdot f_{i+0} + 8 \cdot f_{i+step} - 1 \cdot f_{i+2 \cdot step }}}{{12 \cdot (h \cdot step)^1}}$$| 
|2|3, 5| Any desired | For 3 points $$f_{xx} = \frac{{1 \cdot f_{i-step} - 2 \cdot f_{i+0} + 1 \cdot f_{i+step}}}{{1 \cdot 1.0 \cdot (h \cdot step)^2}}$$ For 5 points $$f_{xx} = \frac{{-1 \cdot f_{i-2 \cdot step} + 16 \cdot f_{i-step} - 30 \cdot f_{i+0} + 16 \cdot f_{i+step} - 1 \cdot f_{i+2 \cdot step}}}{{12 \cdot (h \cdot step)^2}}$$|
|3|5|Any desired | For 5 points $$f_{xxx} = \frac{{-1 \cdot f_{i-2 \cdot step} + 2 \cdot f_{i-step} + 0 \cdot f_{i+0} - 2 \cdot f_{i+step} + 1 \cdot f_{i+2 \cdot step }}}{{2 \cdot (h \cdot step)^3}}$$| 
|4|5|Any desired | For 5 points $$f_{xxxx} = \frac{{1 \cdot f_{i-2 \cdot step} - 4 \cdot f_{i-step} + 6 \cdot f_{i+0} - 4 \cdot f_{i+step} + 1 \cdot f_{i + 2 \cdot step}}}{{1 \cdot (h \cdot step)^4}}$$|

h - is the difference between two points on the grid. 
step - distance between the points on our grid. Points on the grid, and the respective values of the function will be separated by the distance of step*h
<br> 

## Romberg Procedure 

Also, there is a possibility to calculate the derivative at point 0, using generalized romberg procedure. For this we need first to create input files having a logarithmic spacing of the values of energy. Then, the derivatives can be calculated. <br> <br>

A romberg procedure can be requested by the following line in the input file: 

```
Romberg(Order=3,up=1,down=0,a=1.4,min_size_matrix=3)
```

<details> 
<summary> <b> Options </b> </summary> 

**Order** - order of the derivative. So far derivatives of order 1, 2, 3, and 4 are implemented. <br> 
**up** - This shows the number of the column , values of which are to be used as the value of the function which we evaluate (i.e., the f(x) values). <br>
**down** -  This shows the number of the column , values of which are to be used as the grid points(or stencil points). points - This shows number of points to be used in the evaluation of derivative. <br>
**a** - parameter to be used by generalized romberg procedure. Default is 2. <br>
**min_size_matrix** - When evaluating the romberg triangle, this will set the smallest size for a square where the stability region will be located. I.e., min_size_matrix=3, means that the size of the found stability region will be at least a matrix of size 3x3 or more. 
</details>

List of the implemented derivatives is presented in the following table:  

|Order | Number of Points | Formulas| 
|-------------|--------|----------|
|1|3| $$f^{(1)}\approx\delta^{(1),k} = \frac{f(a^kh) - f(-a^kh)}{2a^{k}h}$$ |
|2|3| $$f^{(2)}\approx\delta^{(2),k} = \frac{f(a^kh) + f(-a^kh) - 2f(0)}{(a^{k}h)^2}$$|
|3|5| $$f^{(3)}\approx\delta^{(3),k} = 3\frac{-f(a^{k+1}h) + af(-a^kh)-af(a^kh) + f(a^{k+1}h)}{a(a^2-1)(a^kh)^3}$$
|4|5| $$f^{(4)}\approx\delta^{(4),k} = 12\frac{f(-a^{k+1}h)-a^2f(-a^kh)+2(a^2-1)f(0)-a^2f(a^kh)+f(a^{k+1}h)}{a^2(a^2-1)(a^kh)^4}$$|

The value of derivative is improved using the following iterative formula: <br>

$$P^{p,k} = \frac{a^{2p}P^{p-1,k} - P^{p-1,k+1}}{a^{2p}-1}$$

Where $f^i$ is derivative of order $i$, $h$ is the step, $k$ is related to the distance of the initial point from $x=0$, $p$ is the number of the romberg iteration, $P^{0,k}$ is described by the equations above. <br> 

After the romberg triangle is created, the algorithm is finding the square having the smallest difference between values, and is displaying the average as the value of derivative. <br> 

<b> Example 5 <b>  is presenting an example of using Romberg procedure. <br>


## Making Profiles using Romberg procedure 

Having a set of x values, and a set of f(x) values, we can generate profiles of derivatives: $f^{(1)}(x)$,
$f^{(2)}(x)$,  $f^{(3)}(x)$, and $f^{(4)}(x)$ <br> <br> 

So far, this can only be done from using by using a specific function from the library. <br> 

<details> <summary> Example </summary>

```python
import girona_donostia as gd 
import numpy as np 
import matplotlib.pyplot as plt

x = [i for i in range(1000)]
y = [2*i**2 + i + 3 for i in x]

first_derivative = gd.make_profiles_romberg_procedure(x, y, order = 1, a = 2, min_size_matrix = 2, nr_elements = 6)
#Data is saved in a list of tuples, where the first element is the field value and the second element is the derivative
#[(x1, y1), (x2, y2), ...]
x = np.array(i[0] for i in first_derivative)
y = np.array(i[1] for i in first_derivative)

plt.plot(x, y) 

```


</details>

Where: <br> 
<b> x, y </b> - The derivative of y with respect to x is to be done  <br>
<b> order </b> - Order of the derivative  <br>
<b> a </b> - Coefficient in the generalized romberg procedure. For this calculation keep this one equal to 2. <br>
<b> min_size_matrix </b> - When evaluating Romberg triangle, and looking for the stability region. The minimum rectangular will be of the size of min_size_matrix  <br> 
<b> nr_elements </b> - This is the number of Romberg iterations. I.e., it will use the nr_elements values from left and right from the value where the point is calculated. So, for this calculation, you would need at least 2*2**(nr_elements), of elements to start making the profile. So, to have reasonably accurate profiles, you might need 500-600 files, and then you can set the nr_elements to be equal 6-7. The bigger is the nr_elements, the more romberg iterations there are, the more precise will be the final values of the derivatives. <br>

```python
gd.make_profiles_romberg_procedure( ... )
```

Will return the data in the following format 

```python
[(x1, der_1), (x2, der_2), ..., (xn, der_n)]
```

Where der_n is the derivative of the specified order. 

<b> Bibliography </b> <br>
A generalized Romberg differentiation procedure for calculation of hyperpolarizabilities. THEOCHEM 847, 39–46. (2007) <br> 
doi: https://doi.org/10.1016/j.theochem.2007.08.028

## Curve fit

Also, there is a possibility to evaluate the derivatives by fitting experimental data to a polynomial of order n, and obtaining the derivatives by derivating the resulting polynomial. <br> 

A curve fit can be requested by the following line in the input file: 

```
Curve_Fit(Order=4,up=4,down=3)
```

<details> 
<summary> <b> Options </b> </summary> 

**Order** - order of the derivative. So far derivatives of order 2, 3, 4, 5, 6 are implemented. <br> 
**up** - This shows the number of the column , values of which are to be used as the value of the function which we evaluate (i.e., the f(x) values). <br>
**down** -  This shows the number of the column , values of which are to be used as the grid points(or stencil points). points - This shows number of points to be used in the evaluation of derivative.

</details>

The coefficients of the fitted curve as well as of the first four derivatives are presented in the log file. <br> 

<b> Example 6 </b> is showing an example of using curve fit to get the values of the derivative. 

# Statistics test

Statistical test allows to compare statistically values in two columns. For example, this can be done to compare numerical values with analytical values. <br> 

A statistical test can be requested by the following line in the input file: 

```
Statistics_test(column1=6,column2=8)
```

Where **column1** is column with analytical (true) values, and **column2** is with numerical values. <br> <br> 

<b> Results are present in the log file </b> 

The following statistical tests are implemented: 

|Short name| Full name | Formula | 
|----------|-----------|---------|
|MAE||$$MAE=\frac{\Sigma^n_{i=1} \lvert{True_i - Prediction_i}\rvert}{n}$$|
|MAPE|Mean absolute percentage error |$$MAPE = \frac{1}{n}\Sigma^n_{i=1}\lvert{\frac{True_i-Prediction_i}{True_i}}\rvert$$|
|RMSE|||
|MAX|||


# Adding new formulas 

New formulas/point numbers can be added by request by writing to author, or the code can be changed manually. To add more computing points, we need to find one of the following functions in the ```functions for library.py```

<details>
<summary> <b> Functions for derivatives </b> </summary> 

```python 
def calc_first_derivative(vector_x, f, n_points=3, step = 1):
    ...

def calc_second_derivative(vector_x, f, n_points=3, step = 1):
    ...

def calc_third_derivative(vector_x, f, n_points=5, step = 1):
    ...

def calc_fourth_derivative(vector_x, f, n_points=3, step = 1):
    ...

```

</details> 

Inside these functions we need to find the ```def three_points(i, step, h)``` or any other similar function. And near it we introduce the name for the new desider function, and the formula. Already existing functions can be used as a template. <br> <br>

After it, inside the same derivative function where we introduced our new function, we look for the ```map_function = {...}``` line, and we add the desired keyword, and map it to the name of our desired function. 

<details> 
<summary> <b> Example </b> </summary>

<details> 
<summary> <b> The block of code BEFORE adding new function </b> </summary> 

```python 
    def three_points(i, step, h):
        return (-1*f[i - step]+1*f[i + step])/(2*1.0*(h*step)**1)
    def five_points(i, step, h):
        return (1*f[i-2*step]-8*f[i-1*step]+0*f[i+0]+8*f[i+1*step]-1*f[i+2*step])/(12*1.0*(h*step)**1)
    i = 0
    map_functions = {"3" : three_points, "5" : five_points}

```

</details> 

<details> 
<summary> <b> The block of code AFTER adding new function </b> </summary> 

```python 
    def three_points(i, step, h):
        return (-1*f[i - step]+1*f[i + step])/(2*1.0*(h*step)**1)
    def five_points(i, step, h):
        return (1*f[i-2*step]-8*f[i-1*step]+0*f[i+0]+8*f[i+1*step]-1*f[i+2*step])/(12*1.0*(h*step)**1)
    def new_function(i, step, h):
        return (f[i+step] - f[i])/h
    i = 0
    map_functions = {"3" : three_points, "5" : five_points, "new" : new_function}

```

</details> 

</details>  

But, if the new functions are to be added, the user is encouraged to take a look at this part of code to understand how it works, and debug if needed. 

Also, if the reader wants to add new "orders" of the function, or new ways of computing it, user can define any desired function with the same indentation as the ```calc_first_derivative(...),``` only after it, the reader is required to add the new function, to the mapping of functions in the ```print_derivatives(...)``` function. The mechanism is similar to the one described for adding new points. 