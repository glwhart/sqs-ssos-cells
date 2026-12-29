# Special quasirandom structures and small sets of ordered structures

Structure files for the recommended cells of

G. L. W. Hart and D. Reith, "Revisiting special quasirandom structures and small sets of ordered structures,"
submitted to Physical Review Materials (2026). The preprint is arXiv:2612.37977 (https://arxiv.org/abs/2612.37977).

The 76 structures are the special quasirandom structures (SQSs) and small sets of ordered structures (SSOSs) of the
paper's Table I, for random alloys of two to five species on the FCC, BCC and HCP lattices. Each is given as a VASP
POSCAR (`.vasp`), an ATAT `str.out` and a CIF, and all of them are also in the `struct_enum.out` format of
[enumlib](https://github.com/msg-byu/enumlib) (folder `enumlib/`). `README.txt` explains the file names, the species
labels, the lattice parameter and the SSOS weights, and lists every structure. `mendeleev_numbers.csv` gives the order
in which the elements of an alloy of three to five species go on the labels A, B, C, and so on.

These are the files of the paper's Supplemental Material (`sqs_cells.zip`).

The folder `more_compositions/` adds SQSs chosen after submission by the same method, on all three lattices. They are not
in the paper's table. There are binary SQSs at x = 1/6, 1/5, 1/3 and 2/5 (and 1 − x), cells of 24 and 30 atoms, and SQSs
of 30 and 32 atoms for alloys of three to five species in which one element, chosen by the user, has a different
concentration from the others (for example 1/2, 1/4, 1/4). Its `README.txt` lists each cell with its expected error.

License: CC BY 4.0 (see `LICENSE`).
