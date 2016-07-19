### SiRMS
Simplex representation of molecular structure (SiRMS) - a chemoinformatic tool for calculation of simplex descriptors.  
_Simplex_ - tetraatomic fragment of ﬁxed composition, structure, chirality and symmetry.  
_Simplex descriptor_ - the number of identical simplexes in the structure.
Starting from the version 1.0.0 the support of fragments with any number of atoms was added.

### Project description
This is an open-source implementation of software which calculates simplex (fragment) descriptors for:
* single compounds
* quasi-mixtures of single compounds
* compounds mixtures of any complexity
* chemical reactions

### Important notes
1. This version of software calculates only 2D simplex descriptors.  
2. Standardization of compounds structures before descriptors calculation is absolutely necessary to obtain reliable results (e.g. Chemaxon Standardizer).  
  
### References
1. Kuz’min, V. E.; Artemenko, A. G.; Polischuk, P. G.; Muratov, E. N.; Khromov, A. I.; Liahovskiy, A. V.; Andronati, S. A.; Makan, S. Y. Hierarchic System of QSAR Models (1D-4D) on the Base of Simplex Representation of Molecular Structure - _Journal of Molecular Modelling_, **2005**, 11, 457-467. (basic description)
2. Kuz’min, V. E.; Artemenko, A. G.; Muratov, E. N. Hierarchical QSAR technology based on the Simplex representation of molecular structure - _Journal of Computer-Aided Molecular Design_, **2008**, Volume 22, Issue 6-7, 403-421. (basic description)
3. Kuz’min, V. E.; Artemenko, A. G.; Muratov, E. N.; Polischuk, P. G.; Ognichenko, L. N.; Liahovsky, A. V.; Hromov, A. I.; Varlamova, E. V. Virtual Screening and Molecular Design Based on Hierarchical QSAR Technology - _Recent Advances in QSAR Studies, Challenges and Advances in Computational Chemistry and Physics_, Volume 8, **2010**, 127-176. (old scheme of mixture representation)
4. Mokshyna, E.; Nedostup, V. I.; Polischuk, P. G.; Kuzmin, V. E. ‘Quasi-Mixture’ Descriptors for QSPR Analysis of Molecular Macroscopic Properties. The Critical Properties of Organic Compounds. _Molecular Informatics_, **2014**, Volume 33, 647-654. (quasi-mixture representation)