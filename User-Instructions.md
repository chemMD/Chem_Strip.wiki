## User Instructions

The code in this repository compiles to create an executable name _MD_strip_.

To run the program the file containing all of the input parameters must be present in the same directory as the _MD_strip_ executable. _MD_strip_ is executed on the command in the following way.

    $ ./MD_strip example.inp

Below is an example of input parameters file that can be given to the program. This is the _example.inp_ file in the Github repository.

    example.pdb out.pdb
    example.mdcrd out.mdcrd
    WAT 2
    N1U N1 Cl- Cl-
    log.txt

As of now, the program only reads the input parameters in sequential order. Therefore, the file doesn't need this exact format. It only needs the parameters to be listed in order. However, all of the commands must be provided in order for the program to run.

The _example.pdb_ is the name of the PDB file that the user wants to analyze and process. The PDB must be in the same directory as the executable.

The _out.pdb_ is the name the user wants for the stripped PDB file. It can be anything.

The _example.mdcrd_ is the name of the MDCRD file that the user wants to analyze and process. The MDCRD must be in the same directory as the executable.

The _out.mdcrd_ is the name the user wants for the stripped MDCRD file. It can be anything.

For this program, both the PDB file and the MDCRD file must be in their standard formats.

The _WAT_ in this example is the name of the residue that is to be stripped from the PDB and MDCRD files. If the specified residue isn't present within the PDB or MDCRD files, the program will produce unchanged outputs.

The _2_ in this example is the number of time steps to be analyzed in the MDCRD file.

The _N1U_ in this example is the name of the solute residue to be used in the radial distribution calculation.

The _N1_ in this example is the name of the atom within the solute residue to be used in the radial distribution calculation.

The _Cl-_ in this example is the name of the solvent residue to be used in the radial distribution calculation.

The _Cl-_ in this example is the name of the atom within the solvent residue to be used in the radial distribution calculation.

In the Cl- case, the residue name and the atom name are the same. This can be seen in _example.pdb_. Still both must be specified in order for the program to work.

The _log.txt_ is the name the user wants for the log file.