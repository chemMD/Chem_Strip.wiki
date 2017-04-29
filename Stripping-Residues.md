## Problems with Big Files
Molecular Dynamics Coordinate (MDCRD) files are very large when employing molecular dynamics for the purpose of biomolecular
research. The size of these files can range up to several hundred gigabytes. This leads to the main purpose for creating the
Chem_Strip program: removing unnecessary atoms from MDCRD files and their corresponding Protein Data Bank (PDB) Files.

## Stripping PDB and MDCRD files
This program allows those who employ molecular dynamics in their research to remove any unwanted residues from their PDB and MDCRD files. This inherently shrinks the size of these files, making them more portable and easier to analyze. The user can also specify any residues it wants to use for radial distribution calculations.(Currently, this part of the program is not functional and is not included in the Github repository.) Images of a visualized PDB file (_example.pdb_) and a stripped PDB file (_out.pdb_) are shown below.

[[example.png]] [[out.png]] 

The same is conducted for the MDCRD files but for multiple time steps.

