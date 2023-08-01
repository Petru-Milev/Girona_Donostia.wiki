Input file is very much similar to Gaussian input file, the only difference is the addition of the needed keywords and blocks with information to be read by Python. 

<details>
<summary> <b> Example of Gaussian Input File </b> </summary>

``` 
keywords: gen_e_field_direction(1, 90, 45, -0.0005, 0.0005, 11, spherical, linear) new_kw update_old_chk(zero) basis_set(origin) change_kw(grid1, delete) read_geom()

***kw_basis_set***
Li C N 0
STO-3G
****
***kw_basis_set***

***kw_e_field_calc***
#M062X
new_kw1
new_kw2
geom=check
***kw_e_field_calc***

***start_gaussian_file***
%nproc=2
%mem=12Gb
%Oldchk=hf_M062X_Z+0.chk
%chk=hf_M062X_Z-1.chk
#P M062X
keyword_line 1
keyword_line 2
...
keyword_line n

Performing M062X calculation and saving the results
F=Z-1.dF
dF=0.001au

0 1
@/Users/user/Documents/geometry_test.txt
```
</details>

After the "***start_gaussian_file***" line, the structure is identical to the gaussian File 


The input file can be read using following command in Python:

```python
import numpy as np 
from donostia_girona_import * 

path = "path/to/file"
read_input_file(path)
```

All files will be created in the folder where file is situated. So for each input file, a new folder needs to be created. 

# Keywords 

Keywords will be specified at the beginning of the file after the "keywords: " string. 
Keywords will be indicated in the following format keyword(option1, option2, ...)

In the following table is a general description of the keywords. A detailed description will be given after the table.


|Keyword Name | Options | General <br> Description |
|-------------|--------|-------------|
|gen_e_field_direction| c1, c2, c3, start, finish, step <br> type_coordinates, type_space | __Use of all parameters is mandatory__ <br> __c1__, __c2__, __c3__ - Coordinates of the direction <br> __start__, __finish__, __step__ - Characteristics of the interval where field will be varied <br> __type_coordinates__ - Type in which coordinate system c1, c2, c3 are given <br> Possible options _cartesian_, _spherical_, _cylindrical_ <br> __type_space__ - Type in which the space is provided <br> Possible options are _linear_, _step_, _log_|
|new_kw| None | This will tell the the program to look for new keywords, in case when some methods require change of keywords for some files. (Ex. gen_e_field_direction) <br> For each method the needed keywords will be in the separate block (see detailed description).| 
|update_old_chk| n-1, zero, *file_name* | This keyword will update old checkpoints in all created files. <br> __n-1__ - Files will be referencing the file which has the previous values of  electric field. For example, value (-5, 0, 0) will be referencing (-4, 0, 0), which will be referencing (-3, 0, 0) and so on until it reaches (0, 0, 0) value. oldchk file for the file without electric field will not be updated. <br> __zero__ - All files will be referencing file with (0,0,0) electric field| __*file_name*__ - This option will use as a reference the file indicated in the options. Whole name of the file as you wish to use it in Gaussian needs to be used. <br> This is for the cases when a certain file is to be referenced, or when some of previous methods give error. | 
|basis_set| origin, all, *file_name* | This keyword will introduce the desired basis set in the input files. It will automatically add "/gen" to the first line of keywords if this option has not been specified by the user. <br> __origin__ - This keyword will add basis set only to file with (0, 0, 0) electric field. <br> __all__ - This keyword will add basis set to all files <br> __*file_name*__ - This keyword will add basis set to the file whose name is specified. The full name of the file needs to be specified. This is for the case when we add basis set for a certain file, or when previous options give an error.| 
|change_kw| (word_to_change, *list_of_words) <br> (word_to_delete, delete)| This keyword will change a keyword in the input file, with a word from the list of words. A new folder with the new file inputs will be created. An arbitrary number of changes can be added <br> Using delete as the desired word to change, will delete the desired keyword from the list of keywords. Full name of the keyword needs to be provided|
|read_geom| None | This keyword will tell the program to look for the geometry at the location specified after the "@" sign. Full path for the keyword is to be provided. The geometry will not be added to the files where in gaussian keywords is a specification which implies reading keyword from a fchk file. | 

## Detailed Description of the keywords 

<details>
<summary><b> General Information About The Function </b> </summary> 
<br>
The script will automatically check if for important keywords for certain methods, and if the user forgot to introduce them, then the keyword will be updated automatically. <br> <br>

The script will automatically check for the presence of consecutive empty lines. If in the file will be detected two or more consecutive lines, they will be deleted and only one empty line will remain. 
</details>

<details> 
<summary><b> gen_e_field_direction </b></summary>

This keyword will produce Gaussian input files which will have varying magnitude of electric field in a specified direction. 

__c1, c2, c3__ - <br>
__In cartesian coordinate system__, x, y, z. This coordinates will specify a direction of electric field which will be the same as direction for the vector pointing from origin to c1, c2, c3. <br>
__In spherical coordinate system__, r, $\theta$, $\phi$, which represent radial distance, inclination, and azimuth, respectively. <br>
__In cylindrical coordinate system__, r, $\phi$, h, which represent radial distance, azimuth, and height, respectively. <br> <br>

__start, stop, finish__ -<br> This shows in which range we vary module of electric field. So we can specify having an electric field on (1, 1, 0) direction , and interval being a step interval [-5, 5, 1], will generate values where $\sqrt{{(E_x)^2 + (E_y)^2 + (E_z)^2}} = 5$, $\sqrt{{(E_x)^2 + (E_y)^2 + (E_z)^2}} = 4$, etc. For negative values of the amplitude the direction of the E field is reversed. 

__type_space__ - <br>
The resulting points will be the values of the amplitude of the electric field in the specified direction. <br>
__linear__ - This will generate a space which will have n points equally spaced between start and finish. For example, [-5, 5, 20], will generate values of [-5, -4.5, -4, -3.5 ..., 4.5, 5]. <br> 
__step__ - This will generate a space which will have all points separated by a specified amount, from start to finish. For example, [-5, 5, 1], will generate values of [-5, -4, -3, ..., 2, 3, 4, 5]. All points are separated by the value of 1. <br>
__log__ - This will generate a log10 space which will have all points separated logarithmically. For example, the sequence [10, 10000, 4], will generate values of [10, 100, 1000, 10000].<br> __Attention, this type of space has not yet been verified for possible errors and bugs!__ <br> <br> 

In case when different keywords are wanted with the files generated by this keyword, this keywords will be indicated in a separate block, before the section ```***start_gaussian_file***``` <br>
Example of the block 

```
***kw_e_field_calc***
#M062X
new_kw_line_1
new_kw_line_2
...
new_kw_line_n
***kw_e_field_calc***
``` 
Obligatory, a ```new_kw``` keyword needs to be added to read the keywords
</details> 

<details> 
<summary><b> basis_set </b></summary> <br>

**origin** - This option will add basis set only to file with (0, 0, 0) electric field. <br>
**all** - This option will add basis set for all files. <br>
**file_name** This option will add basis set for the file whose name is specified. <br> 
<br><br>
Basis set set to be introduced in the files needs to be specified in a separate block, before the ```***start_gaussian_file``` section. 

```
***kw_basis_set***
Li N 0
STO-3G
****

C 0 
STO-6G
****
```
</details>

<details>
<summary><b>change_kw</b></summary>
<br>
The new created folders will be in the folder where the initial folder with file is. 
</details>