## Addressing Counter poise error
### What is the counterpoise error
The counterpoise error occurs as a result of using a different number of basis functions for the monomers and the dimer. Generally, a calculation will be more accurate if more basis functions are present. Thus, in and ideal situation you would use the same number and type of basis functions for your dimer calculation as you do for your monomers. Typically, this is not a large error especially if the monomers are separated by distances greater than 4 Angstroms. Even at distances less than 4 Angstroms the counter poise error remains small. Regardless, if you are concerned about this error it can be addressed with calc_J. 

### Setup
Similar to Tutorial 1, you will need 3 input files for monomer 1, monomer 2 and the dimer. As an example I have included some sample input files with the ethylene system used previously in Tutorial 1. They can be found in: GAUSSIANFILES/CounterPoise/

ref.gjf
1_B.gjf
1_pair.gjf

Notice that AB.gjf input file has not been changed at all from what is used in Tutorial 1. However, both the A.gjf and B.gjf files have been changed. These files contain all the atoms for the full dimer system with the exception that the -Bq label has been appended to the atoms belonging to monomer B in A.gjf and to the atoms belonging to monomer A in B.gjf. 

The -Bq symbol in essence allows the Gaussian program to use the basis functions for any atom without including the charge from the nucleus or it's electrons. Thus:

H-Bq 

Will add the basis functions for a hydrogen atom without it's charges. H-Bq can be thought of as a ghost atom. 