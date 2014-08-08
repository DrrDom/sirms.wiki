**-h, --help**  
Displays help page in console.
  
### Mandatory arguments:
**-i input.sdf, --in input.sdf**  
Path to the sdf-file, containing single compounds.  
  
**-o output.txt, --out output.txt**  
Path to the output tab-separated text file, where calculated descriptors will be saved. It contains compounds in rows and descriptors in columns. The first line of the file is a header containing the names of descriptors, the first column contains the names of compounds.  
  
### Optional arguments:
**-n, --nodict**  
Project folder contains json-file, which is a dictionary of precomputed simplexes. By default the orgram use this dictionary to speed to calculation. But there is a limitation - only single (1), double (2), triple (3) and aromatic (4) bond types are allowed. If you have other bond types in your structures then set this flag. After that calculation will begin slower (~2-3x) but will be able to handle any bond type.
  
**-d [space-separated list of keywords], --diff [space-separated list of keywords]**  
Example to use **-d elm chg**  
By default each atom in simplex is marked by the corresponding element symbol. To extend the structure representation to capture important potential interactions there is an opportunity to mark atoms according to their properties (e.g. partial atomic charge, polarizability, etc). To do this user should prepare file of specific format and name. Name of the file should coincide with the name of input sdf-file and has a unique extension, which will be used as a keyword.  
File format:  
```Textile  
First line contains arbitrary text which explains file content, e.g. atom charge  
---  
ethanol
1 -0.04070090
2  0.06030813
3 -0.23511719
4  0.01623916
5  0.01623916
6  0.01623916
7  0.02312202
8  0.02312202
9  0.12054842
---
n-butanol
...  
```  
The first line is necessary and but can contains arbitrary text. "---" is a separator between single compounds records. Each record starts from the name of compounds, all next lines consist of atom number and corresponding value separated by one or more spaces.  
  
E.g. you want to include information about charges into description calculation and you have an input file "structures.sdf". Then you need to calculate partial atomic charges and create in the same folder file "structures.chg". Since the atomic characteristics are continuous values they should be split on bins, and each bin will receive its own label starting from "A" and so on. To specify threshold for bins you need to create file "setup.txt", each line has following format:  
```Textile  
chg=-0.5<0<0.5  
```  
This means that for "chg" property four bins will be created and atoms of the first bin (having charge less then or equal -0.5) will be marked by label "A", atoms from the second bin (having charge in the range (-0.5;0]) will be marked by label "B" and so on.