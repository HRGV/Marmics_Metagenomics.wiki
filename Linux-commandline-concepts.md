# Linux commandline concepts

## create softlinks to files
A softlink is very helpful to avoid having the same data copied all over the file system. You can e.g. link all read files in the raw_files into the current directory with 
    ln -s ../raw_files/*.gz .



