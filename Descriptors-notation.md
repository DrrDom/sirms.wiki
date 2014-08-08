The name of descriptors consists of several sections separated by vertical bar symbol.  
  
Examples:  
`S|A|chg|A,B,B,B|0,0,0,1,0,0|2`  
`S|A|elm|C,C,C,H|1,0,0,0,0,1|3`  
`M|A|elm|C,C,C,C|1,1,0,0,0,0|4`  
`M|A|elm|1C,1C,1C,2C|1,0,0,0,0,0|2`  
  
The **first section** contains "S" (single compound descriptor) or "M" (descriptor of a mixture).  
The **second section** contains chirality label. For now this is only "A" which means any type of stereoconfiguration. Current version doesn't consider chirality.  
The **third section** contains information about atom labels. "elm"  means elements, "chg" means user-specified property (e.g. charges), and so on. Defined by -d key in command line.  
The **fourth section** contains atom labels separated by commas. The number before label indicates order number of component to which this atom belongs. The fourth example is a simplex where first three atoms belongs to the first component and the fourth atom belongs to the second component. See -r command line argument.  
The **fifth section** contains bond types separated by commas. The first number is a bond type between atom at first and second positions in atom labels section. The second number - bond type between first and third atoms, the third number - bond type between first and fourth atoms, the fourth number - bond type between second and third atoms, and so on. In short words this is a linear representation of upper triangle of matrix of bonds.  
The **sixth section** contains number of simplex type. For tetraatomic fragments only 11 types of connections are possible.