# Compiling

The code is simple enough to compile after downloading all you really need is the g++ compiler. I have tested it on linux operating systems. 

Simply cd into the home directory and type make. 

    cd QC_TOOLS
    mkdir build
    cd build
    cmake ../
    make
    sudo make install

This should generate an executable called calc_J. To understand how to run the code simply type:

    calc_J -h

Or take a look at the tutorials. 

### Note
The build process has been updated to use cmake, you will need to have version 2.8 or higher to compile.

# CMake Flags
Additional flags can be passed to cmake for additional customization if needed for instance instead of calling cmake alone as shown above `cmake ../` one can insert flags like so:

    cmake -DLOG_LEVEL=1 ../

## Flags
LOGLEVEL - By setting variable to an integer value of 1 or more it will display additional information when calc_J is called. The level of verbosity increases with the integer value passed to it. 