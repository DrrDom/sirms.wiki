Files which are used for demonstration are located in `example` dir of the repository.  
  
### Descriptors of single compounds  
  
1. Default call is used to calculate simplex descriptors of single compounds with atoms labelled by elements. Only tatraatomic fragments fully connected or consisting of two disconnected parts will be calculated.  
`sirms.py -i example/molecules.sdf -o example/output01.txt`  
  
2. Calculate counts of fragments with 2 to 6 atoms labelled by element and consisting of maximum two disconnected parts.  
`sirms.py -i example/molecules.sdf -o example/output02.txt --min_atoms 2 --max_atoms 6`  
  
3. Calculated counts of fully connected fragments with 2 to 6 atoms labelled by element.  
`sirms.py -i example/molecules.sdf -o example/output03.txt --min_atoms 2 --max_atoms 6 --max_components 1`  
  
4. Calculate counts of fragments with 2 to 6 atoms labelled by element and consisting of maximum two disconnected parts. Hydrogens are suppressed.  
`sirms.py -i example/molecules.sdf -o example/output04.txt --min_atoms 2 --max_atoms 6 -x`  
  
5. Calculate counts of fragments with 2 to 5 atoms labelled by partial atomic charge, lipophilicity, hydrogen bonding and refractivity. Fragments contain up to two disconnected parts.      
  
* First let's generate atomic properties by using external program (Chemaxon cxcalc)  
`/utilities/calc_atomic_properties_chemaxon.py -i example/molecules.sdf -o example/molecules_labeled.sdf`  
Several additional fields appeared in the new sdf-file which contain values of atomic properties.  
  
* Generate counts of fragments with 2 to 4 atoms labelled by element, charge, lipophilicity, refractivity, hydrogen bonding. Fragments consist of up to two disconnected parts. Hydrogens are suppressed.  
`sirms.py -i example/molecules_labeled.sdf -o example/output05.txt --min_atoms 2 -x -a elm CHARGE LOGP HB REFRACTIVITY`  
  
### Quasi-mixture descriptors of single compounds  
  
6. Calculate quasi-mixture descriptors for single compounds. Fragments will contain from 2 to 6 atoms labelled by charge, lipophilicity and hydrogen bonding with suppressed hydrogens.  
`sirms.py -i example/molecules_labeled.sdf -o example/output05.txt --min_atoms 2 --max_atoms 6 -q -x -a CHARGE LOGP HB`  
  
### Mixture descriptors  
  
