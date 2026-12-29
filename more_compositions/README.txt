Binary special quasirandom structures (SQSs) at x = 1/6, 1/5, 1/3 and 2/5 (and 5/6, 4/5, 2/3, 3/5) on the FCC, BCC and HCP
lattices. They were chosen after the paper was submitted, by the same method as its binary SQSs, from every arrangement of
the cells of 18, 20, 24 and 30 sites. They are not in the paper's table of recommended cells. The last section of this
file covers twelve more SQSs, for alloys of three to five species with one element at a different concentration.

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

THREE TO FIVE SPECIES WITH ONE ELEMENT DIFFERENT

  These twelve SQSs are for alloys of three to five species in which one element, X, has a different concentration from
  the others, and the others are equal. For three species the compositions are X = 1/2 with 1/4 of each of the other two,
  and X = 1/5 with 2/5 of each of the other two; for four species X = 2/5 with 1/5 of each of the others; for five species
  X = 1/3 with 1/6 of each of the others. There is one SQS for each lattice and composition. They were chosen after the
  paper was submitted, by the method of the binary SQSs above, from cells of up to 32 sites, and they are not in the paper.

  The user chooses which element of the alloy is X, and it goes on the sites labeled X. The other elements go on A, B, C
  and D in order of increasing Mendeleev number, so that A is the one with the smallest (mendeleev_numbers.csv, as for
  the paper's cells of three to five species). For example, for Mo(1/2)Nb(1/4)Ta(1/4) on BCC, use
  sqs_bcc_32atoms_X16A8B8 with X = Mo, A = Ta (52) and B = Nb (53).

  The files follow the conventions above. Names are sqs_<lattice>_<N>atoms_<contents> with X first. The enumlib files are
  enumlib/struct_enum_<lattice>_<ternary|quaternary|quinary>.out, and in them and in the labelings below label 0 is X and
  labels 1, 2, 3 and 4 are A, B, C and D.

  error: the expected error in the energy of the random alloy, for a chemistry not used in the choice, in units of sigma_E:
  the root mean square of the held-out errors, each alloy in turn left out of the choice, over every alloy and every choice
  of X among its elements (energies from the eSEN-30M-OAM potential; 120 FCC, 55 BCC and 82 HCP alloys of three species,
  210, 70 and 126 of four, and 252, 56 and 125 of five). largest: the largest of those held-out errors.

  The errors are 0.015 to 0.041 sigma_E on FCC and BCC and 0.084 to 0.094 on HCP. Of the twelve, the HCP ternary SQS at
  X = 1/2 is the least stable choice: which cell is chosen depends most on which alloys are used to choose it (the
  standard error of its error, over the alloys left out, is 0.044 sigma_E, against 0.014 or less for the other eleven).

  (name, lattice, composition, number of atoms N, HNF a b c d e f, labeling, error, largest, file and structure number in enumlib/)

  sqs_fcc_32atoms_X16A8B8      FCC  X 1/2, A B 1/4 each       N = 32  1 1 2 3 10 16   00001200110002020102202111000221  0.035  0.11  enumlib/struct_enum_fcc_ternary.out #1
  sqs_fcc_30atoms_X6A12B12     FCC  X 1/5, A B 2/5 each       N = 30  1 0 1 1 11 30   001020212121110112202122221112    0.041  0.20  enumlib/struct_enum_fcc_ternary.out #2
  sqs_bcc_32atoms_X16A8B8      BCC  X 1/2, A B 1/4 each       N = 32  1 2 4 3 4 8     00000112102202101021220000002101  0.015  0.05  enumlib/struct_enum_bcc_ternary.out #1
  sqs_bcc_30atoms_X6A12B12     BCC  X 1/5, A B 2/5 each       N = 30  1 0 1 4 12 30   001111212120022210011221212122    0.025  0.10  enumlib/struct_enum_bcc_ternary.out #2
  sqs_hcp_32atoms_X16A8B8      HCP  X 1/2, A B 1/4 each       N = 32  1 0 2 1 0 8     00002102211021000022112000020011  0.094  0.36  enumlib/struct_enum_hcp_ternary.out #1
  sqs_hcp_30atoms_X6A12B12     HCP  X 1/5, A B 2/5 each       N = 30  1 0 1 2 4 15    011121011122202222101220122110    0.084  0.23  enumlib/struct_enum_hcp_ternary.out #2
  sqs_fcc_30atoms_X12A6B6C6    FCC  X 2/5, A B C 1/5 each     N = 30  1 0 1 4 18 30   000100330112222031000313230102    0.041  0.19  enumlib/struct_enum_fcc_quaternary.out #1
  sqs_bcc_30atoms_X12A6B6C6    BCC  X 2/5, A B C 1/5 each     N = 30  1 0 1 11 22 30  000010222031030323111020303012    0.026  0.09  enumlib/struct_enum_bcc_quaternary.out #1
  sqs_hcp_30atoms_X12A6B6C6    HCP  X 2/5, A B C 1/5 each     N = 30  1 2 5 1 0 3     020011101030330200023032123021    0.089  0.40  enumlib/struct_enum_hcp_quaternary.out #1
  sqs_fcc_30atoms_X10A5B5C5D5  FCC  X 1/3, A B C D 1/6 each   N = 30  1 0 1 2 8 30    001314004113242220040331302004    0.029  0.15  enumlib/struct_enum_fcc_quinary.out #1
  sqs_bcc_30atoms_X10A5B5C5D5  BCC  X 1/3, A B C D 1/6 each   N = 30  1 0 1 9 25 30   001300343042013423402011201402    0.026  0.10  enumlib/struct_enum_bcc_quinary.out #1
  sqs_hcp_30atoms_X10A5B5C5D5  HCP  X 1/3, A B C D 1/6 each   N = 30  1 0 1 2 4 15    002421003041402010123403123304    0.085  0.31  enumlib/struct_enum_hcp_quinary.out #1
