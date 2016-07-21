## Gaussian input file

To calculate the charge transfer integral you will need the minimized atomic orbital coefficients from wave function calculations. If using Gaussian you can tell the program to output this information using the following keywords:

    nosymm punch=mo iop(3/33=1)

After the run you should have generated the correct output files. 

## Gaussian output files

### Fort.7 

The fort.7 file contains the coefficients for each molecular orbital. 

### .log 

The .log file should contain information related to the overlap matrix which is needed to calculate the transfer integral.