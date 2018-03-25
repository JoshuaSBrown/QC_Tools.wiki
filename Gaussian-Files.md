## Gaussian input file .com or .gjf

To calculate the charge transfer integral between two molecules you will need the minimized atomic orbital coefficients calculated from quantum chemical calculations. If using Gaussian you can tell the program to output this information using the following keywords:

    nosymm punch=mo iop(3/33=1)

Three separate calculations are needed to calculate the charge transfer integral of a dimer system each of them should contain the keywords shown above. 

 * Calculation of dimer system consisting of monomer 1 and monomer 2
 * Calculation of monomer 1
 * Calculation of monomer 2

NOTE if you receive an error, it may be the result of differences in the number of AO or MO printed to the fort.7 files. Gaussian does this if for instances the overlap contribution is negligible to save on the computational cost. However, all orbitals are needed in this calculation. To include them you can add the keyword:

    int=nobasistransform

Both monomer 1 and 2 calculations should remain in the same positions as they appear in the dimer calculation.  

After the run you should have generated the correct output files. 

#### Note

In previous versions of `calc_J` it was necessary to ensure the atom labels in the gaussian input files (.gjf) files appeared in the same order as they did in the dimer input files (.gjf). This is no longer necessary if the Gaussian calculations are run with the `pop=full` keyword. This allows outputs the arrangement of the basis functions in the .log files. `calc_J` is then able to automatically line up the appropriate basis functions with the appropriate atoms. 

## Gaussian output files

### Fort.7 

The fort.7 file contains the coefficients for each molecular orbital. To run with `calc_J` the fort.7 file must be relabeled with a (.pun) extension. 
### .log 

The .log file should contain information related to the overlap matrix which is needed to calculate the transfer integral.