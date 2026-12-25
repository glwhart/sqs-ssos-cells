Binary special quasirandom structures (SQSs) at x = 1/6, 1/5, 1/3 and 2/5 (and 5/6, 4/5, 2/3, 3/5) on the FCC, BCC and HCP
lattices. They were chosen after the paper was submitted, by the same method as its binary SQSs, from every arrangement of
the cells of 18, 20, 24 and 30 sites. They are not in the paper's table of recommended cells.

FILES, NAMES, SPECIES, LATTICE AND COMPACT DESCRIPTION

  As in ../README.txt: <name>.vasp (POSCAR), <name>.str.out (ATAT), <name>.cif (P1), and enumlib/struct_enum_<lattice>_binary.out
  (input of enumlib's aux_src/makeStr.py). Names are sqs_<lattice>_<N>atoms_<contents>; for example sqs_fcc_30atoms_A25B5 is
  the FCC SQS at x = 1/6, and sqs_fcc_30atoms_A5B25 is the same cell at x = 5/6 with A and B exchanged. For A(1-x)B(x), x is
  the fraction of B. Atoms sit on the ideal sites; lengths are in units of the lattice parameter a. The HNF (a b c d e f)
  and the labeling (0 = A, 1 = B, in the site order of enumlib's struct_enum.out and makeStr.py) define each cell exactly.

ERRORS

  error: the expected error in the energy of the random alloy, for a chemistry not used in the choice, in units of sigma_E
  (the standard deviation of that chemistry's formation energies): the root mean square of the held-out errors, each alloy
  in turn left out of the choice (both A-B namings; 43 FCC, 22 BCC and 75 HCP alloys, energies from the eSEN-30M-OAM
  potential). largest: the largest of those held-out errors. A cell and its A-B exchange share these numbers.

STRUCTURES

  (name, lattice, composition, number of atoms N, HNF a b c d e f, labeling, error, largest, file and structure number in enumlib/)

  sqs_fcc_30atoms_A25B5    FCC  x = 1/6   N = 30  1 0 1 2 25 30  100011001000000010000000000000  0.031  0.08  enumlib/struct_enum_fcc_binary.out #1
  sqs_fcc_30atoms_A5B25    FCC  x = 5/6   N = 30  1 0 1 2 25 30  011100110111111101111111111111  0.031  0.08  enumlib/struct_enum_fcc_binary.out #2
  sqs_fcc_30atoms_A24B6    FCC  x = 1/5   N = 30  1 0 1 3 25 30  110000000100001001000100000000  0.043  0.17  enumlib/struct_enum_fcc_binary.out #3
  sqs_fcc_30atoms_A6B24    FCC  x = 4/5   N = 30  1 0 1 3 25 30  001111111011110110111011111111  0.043  0.17  enumlib/struct_enum_fcc_binary.out #4
  sqs_fcc_30atoms_A20B10   FCC  x = 1/3   N = 30  1 0 1 4 8 30   110110101100001100000010000000  0.024  0.06  enumlib/struct_enum_fcc_binary.out #5
  sqs_fcc_30atoms_A10B20   FCC  x = 2/3   N = 30  1 0 1 4 8 30   001001010011110011111101111111  0.024  0.06  enumlib/struct_enum_fcc_binary.out #6
  sqs_fcc_30atoms_A18B12   FCC  x = 2/5   N = 30  1 0 1 8 14 30  110110001101001100010010100000  0.064  0.25  enumlib/struct_enum_fcc_binary.out #7
  sqs_fcc_30atoms_A12B18   FCC  x = 3/5   N = 30  1 0 1 8 14 30  001001110010110011101101011111  0.064  0.25  enumlib/struct_enum_fcc_binary.out #8
  sqs_bcc_24atoms_A20B4    BCC  x = 1/6   N = 24  1 0 2 10 3 12  100110000000010000000000        0.034  0.09  enumlib/struct_enum_bcc_binary.out #1
  sqs_bcc_24atoms_A4B20    BCC  x = 5/6   N = 24  1 0 2 10 3 12  011001111111101111111111        0.034  0.09  enumlib/struct_enum_bcc_binary.out #2
  sqs_bcc_30atoms_A24B6    BCC  x = 1/5   N = 30  1 0 1 2 5 30   110000110010000000001000000000  0.038  0.09  enumlib/struct_enum_bcc_binary.out #3
  sqs_bcc_30atoms_A6B24    BCC  x = 4/5   N = 30  1 0 1 2 5 30   001111001101111111110111111111  0.038  0.09  enumlib/struct_enum_bcc_binary.out #4
  sqs_bcc_30atoms_A20B10   BCC  x = 1/3   N = 30  1 0 1 2 10 30  110101000001001101000101000000  0.063  0.18  enumlib/struct_enum_bcc_binary.out #5
  sqs_bcc_30atoms_A10B20   BCC  x = 2/3   N = 30  1 0 1 2 10 30  001010111110110010111010111111  0.063  0.18  enumlib/struct_enum_bcc_binary.out #6
  sqs_bcc_30atoms_A18B12   BCC  x = 2/5   N = 30  1 0 1 3 3 30   111110101000010110001000010000  0.045  0.18  enumlib/struct_enum_bcc_binary.out #7
  sqs_bcc_30atoms_A12B18   BCC  x = 3/5   N = 30  1 0 1 3 3 30   000001010111101001110111101111  0.045  0.18  enumlib/struct_enum_bcc_binary.out #8
  sqs_hcp_30atoms_A25B5    HCP  x = 1/6   N = 30  1 2 5 1 0 3    001010110000000100000000000000  0.065  0.16  enumlib/struct_enum_hcp_binary.out #1
  sqs_hcp_30atoms_A5B25    HCP  x = 5/6   N = 30  1 2 5 1 0 3    110101001111111011111111111111  0.065  0.16  enumlib/struct_enum_hcp_binary.out #2
  sqs_hcp_30atoms_A24B6    HCP  x = 1/5   N = 30  1 0 1 2 4 15   010000001010000100011000000000  0.064  0.22  enumlib/struct_enum_hcp_binary.out #3
  sqs_hcp_30atoms_A6B24    HCP  x = 4/5   N = 30  1 0 1 2 4 15   101111110101111011100111111111  0.064  0.22  enumlib/struct_enum_hcp_binary.out #4
  sqs_hcp_30atoms_A20B10   HCP  x = 1/3   N = 30  1 0 3 2 0 5    001101000011100110000000100100  0.062  0.21  enumlib/struct_enum_hcp_binary.out #5
  sqs_hcp_30atoms_A10B20   HCP  x = 2/3   N = 30  1 0 3 2 0 5    110010111100011001111111011011  0.062  0.21  enumlib/struct_enum_hcp_binary.out #6
  sqs_hcp_30atoms_A18B12   HCP  x = 2/5   N = 30  1 2 3 0 2 5    001010111100100110011000100000  0.090  0.29  enumlib/struct_enum_hcp_binary.out #7
  sqs_hcp_30atoms_A12B18   HCP  x = 3/5   N = 30  1 2 3 0 2 5    110101000011011001100111011111  0.090  0.29  enumlib/struct_enum_hcp_binary.out #8
