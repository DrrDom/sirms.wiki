Files which will be used for demonstration are located in `examples` dir of the repository.  
  
1. Calculate all possible simplex descriptors for the set of single compounds with atoms represented by elements.  
`sirms.py -i example/molecules.sdf -o example/output01.txt`  
  
2. Calculate simplex descriptors of extended type for the set of compounds with atoms represented by elements.  
`sirms.py -i example/molecules.sdf -o example/output02.txt -t extended`  
  
3. Calculate all possible simplex descriptors for the set of single compounds with atoms represented by elements and partial atomic charges.  
`sirms.py -i example/molecules.sdf -o example/output03.txt -d elm chg`  
Files "molecules.chg" with pre-calculated atomic charges and "setup.txt" with settings of label generation for charges should be in the same directory along the input sdf=file.  

4. Calculate all possible simplex descriptors for the set of single compounds with atoms represented by elements on all available cores with detailed progress.  
`sirms.py -i example/molecules.sdf -o example/output04.txt -c all -v`  

5. Calculate all possible simplex descriptors for the set of single compounds with atoms represented by elements excluding hydrogens.  
`sirms.py -i example/molecules.sdf -o example/output05.txt -x`  

6. Calculate all possible simplex descriptors for the compounds mixtures with atoms represented by elements on several cores with detailed progress.  
`sirms.py -i example/molecules.sdf -o example/output06.txt -m examples/mixtures.txt -c -2 -v`  
Negative value of the number of cores means that descriptors for single compound will be calculated on a single core and descriptors for mixtures will be calculated on two cores.

7. Calculate all possible simplex descriptors for the compounds mixtures with atoms represented by elements. Roles of components are known and should be taken into account during descriptors calculation.  
`sirms.py -i example/molecules.sdf -o example/output07.txt -m examples/mixtures.txt -r`  
