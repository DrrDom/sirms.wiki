Files which are used for demonstration are located in `example` dir of the repository.  
  
1. Default call is used to calculate simplex descriptors of single compounds with atoms labelled by elements. Only tatraatomic fragments fully connected or consisting of two disconnected parts will be calculated.  
`sirms.py -i example/molecules.sdf -o example/output01.txt`  
  
2. Calculate counts of fragments with 2 to 6 atoms labelled by element and consisting of maximum two disconnected parts.  
`sirms.py -i example/molecules.sdf -o example/output02.txt --min_atoms 2 --max_atoms 6`  
  
3. Calculate counts of fragments with 2 to 5 atoms labelled by partial atomic charge, lipophilicity, hydrogen bonding and refractivity. Fragments contain up to two disconnected parts.  
* First let's generate atomic properties using external program (Chemaxon cxcalc)  
`/utilities/calc_atomic_properties_chemaxon.py -i example/molecules.sdf -o example/molecules_labeled.sdf`  
Files "molecules.chg" with pre-calculated atomic charges and "setup.txt" with settings of label generation for charges should be in the same directory along the input sdf=file.  

4. Calculate all possible simplex descriptors for the set of single compounds with atoms represented by elements on all available cores with detailed progress.  
`sirms.py -i example/molecules.sdf -o example/output04.txt -c all -v`  

5. Calculate all possible simplex descriptors for the set of single compounds with atoms represented by elements excluding hydrogens.  
`sirms.py -i example/molecules.sdf -o example/output05.txt -x`  

6. Calculate all possible simplex descriptors for the compounds mixtures with atoms represented by elements on several cores with detailed progress.  
`sirms.py -i example/molecules.sdf -o example/output06.txt -m example/mixtures.txt -c -2 -v`  
Negative value of the number of cores means that descriptors for single compound will be calculated on a single core and descriptors for mixtures will be calculated on two cores.

7. Calculate all possible simplex descriptors for the compounds mixtures with atoms represented by elements. Roles of components are known and should be taken into account during descriptors calculation.  
`sirms.py -i example/molecules.sdf -o example/output07.txt -m example/mixtures.txt -r`  
