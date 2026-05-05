This is the archived data repository for the article "Accuracy Diagnostics
for Natural Orbitals from the Contracted Schr\"odinger Equation",
by Jerzy Cioslowski and Krzysztof Strasburger,
submitted to the Journal of Chemical Theory Computation.

You need following programs for unpacking the archive file: tar (available
in any unix-family system), and bzip3 (https://github.com/iczelia/bzip3).
Each directory created at unpacking time, is named as the chemical symbol of
given system, and contains the files with explicitly correlated Gaussian
wavefunctions (name-M.wfn, where M is the number of basis functions),
one-electron basis sets for the natural orbitals (basis-irrep-N.dat, where
irrep is the symbol of the irreducible representation of proper point group,
and N is the number of basis functions), and the results of the calculations
of the accuracy diagnostics. Among the latter, M/N/symbol-irrep-M-N.out
files are raw output files, while M/N/symbol-irrep-M-N.dat files contain
processed output, divided to parts related to the diagnostics that describe
the influence of the inaccuracy of the wavefunction, the incompleteness of the
one-electron basis, and assess the general inaccuracy of the occupation
numbers.

Consecutive columns in each section of the processed file contain the
ordinal number of the natural orbital, the occupation number obtained as the
eigenvalue of the 1-RDM projected onto the orbital basis (Gamma), square of the
natural amplitude (only for two-electron singlets, zero otherwise), diagonal
element of alternative 1-RDM (Gamma~) calculated as described in the article,
and square roots of Gamma~*Gamma~^T, and Gamma~^T*Gamma~ (should be the same).
