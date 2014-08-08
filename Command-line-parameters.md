**-h, --help**  
Displays help page in console.
  
### Mandatory arguments:
**-i, --in**  
Use: -i input.sdf
Path to the sdf-file, containing single compounds.  
  
**-o, --out**  
Use: -o output.txt
Path to the output tab-separated text file, where calculated descriptors will be saved. It contains compounds in rows and descriptors in columns. The first line of the file is a header containing the names of descriptors, the first column contains the names of compounds.  
  
### Optional arguments:
**-n, --nodict**  
Use: -n
Project folder contains json-file, which is a dictionary of precomputed simplexes. By default the orgram use this dictionary to speed to calculation. But there is a limitation - only single (1), double (2), triple (3) and aromatic (4) bond types are allowed. If you have other bond types in your structures then set this flag. After that calculation will begin slower (~2-3x) but will be able to handle any bond type.
  
**-d [space-separated list of keywords], --diff [space-separated list of keywords]**  
Use: -d elm chg  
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
  
**-t, --types**  
Use: -t extended  
There are three possible options "all", "extended", "bounded". Default value "all".  
11 base simplex types are available depending on connections between atoms in simplexes. Bounded types include simplexes in which all atoms connected (e.g. CC(C)C or CCCC or C1CC1C, etc in SMILES notation). Extended types include additionally some simplexes in which not all atoms connected (e.g. CCC.C or CC.CC in SMILES notation), but not include simplexes like C.C.C.C and CC.C.C (consisting of three and four disconnected fragments). All types include all 11 possible types of simplexes. The last option requires more time to compute simplex descriptors.  
  
**-m, --mixtures**  
Use: -m mixtures.txt  
This option specify the path to the file containing information about composition of mixtures. It should be used if you need to calculate descriptors for mixtures of chemical compounds. File format:  
```Textile
!relative ratio
ethanol	acetone	1	1
n-butanol	acetone	1	2
i-propanol	butanone-2	1	3
i-propanol	cyclopentanone	2	1
```  
The first line contains one of the two possible options "!relative ratio" or "!absolute ratio". Depending on this mixture simplex descriptors will be weighted differently.  Next lines contains tab-separated name of components from sdf input file and their amount in relative units (relative ratio) or in molar units (absolute ratio). You may specify mixtures with different number of compounds in a single file.  
  
**-r, --mix_ordered**  
Use: -r  
If set this flag then program will distinguish components in mixtures by their order in mixtures.txt file and mixtures ethanol:acetone and acetone:ethanol will be considered as different and will have different descriptors. Otherwise the order of components in a mixture.txt file will not influence calculated descriptors. This option can be useful if you confident that components have different roles, e.g. host-guest complexes, ligand-receptor complexes, etc.  
  
**-c, --ncores**  
Use: -c 2  
Default value - 1. Specify the number of cores to calculate descriptors in parallel. You may use "all" which will utilizes all available cores on the machine. You may specify any positive integer value which means that descriptors for single compounds and descriptors for mixtures will be calculated on that number of cores. You may also specify any negative integer value which means that calculation of single compounds will be performed on a single core, but descriptors of the mixtures will be calculated on a specified number of cores.  
The last option is recommended, because single compounds are usually contain small number of atoms (<60-80) and descriptors are calculated very fast, but at the same time there is a significant overhead when such small chunks of data distributed over multiple cores.  
  
**-v, --verbose**  
Use: -v  
Shows details on the screen about calculation process.  
  
**-x, --noH**  
Use: -x  
If set this flag then only non-hydrogen atoms will be considered during descriptors calculation. Can significantly increase calculation speed at the cost of somewhat lower discriminative ability of descriptors set.  
  
**-f, --fragments**  
Use: -f fragments.txt  
Set the path to the text file which contains information about fragments which should be excluded from the structure of compound during descriptors calculation. File format:
```Textile
cyclopentanone	carbocycle	1	2	3	4	5
```
There is no header in the file. Each line is a tab-separated and contained compound name, fragment name and indexes of atoms belonging to the named fragment which will be excluded at descriptor generation process. This option is useful if you want to estimate contribution of separate fragments into the target property.