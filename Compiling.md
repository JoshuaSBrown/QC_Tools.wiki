## Compiling

The code is simple enough to compile after downloading all you really need is the g++ compiler. I have tested it on linux operating systems. 

### Note
The build process has been updated to use cmake you will need to have version 2.8 or higher to compile

Simply cd into the home directory and type make. 

    cd QC_TOOLS
    mkdir build
    cd build
    cmake ../
    make
    sudo make install

This should generate an executable called calc_J. To understand how to run the code simply type:

    calc_J -h
