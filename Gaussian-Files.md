## Gaussian input file .com or .gjf

To calculate the charge transfer integral between two molecules you will need the minimized atomic orbital coefficients calculated from quantum chemical calculations. If using Gaussian you can tell the program to output this information using the following keywords:

    nosymm punch=mo iop(3/33=1)

Three separate calculations are needed to calculate the charge transfer integral of a dimer system each of them should contain the keywords shown above. 

 * Calculation of dimer system consisting of monomer 1 and monomer 2
 * Calculation of monomer 1
 * Calculation of monomer 2

NOTE if you receive an error, it may be the result of differences in the number of AO or MO printed to the fort.7 files. Gaussian does this if for instances the overlap contribution is negligible to save on the computational cost. However, all orbitals are needed in this calculation. To include them you can change the line iop(3/33=1) to:

    iop(3/33=1,3/59=10)

Both monomer 1 and 2 calculations should remain in the same positions as they appear in the dimer calculation.  

After the run you should have generated the correct output files. 

## Gaussian output files

### Fort.7 

The fort.7 file contains the coefficients for each molecular orbital. 

### .log 

The .log file should contain information related to the overlap matrix which is needed to calculate the transfer integral.