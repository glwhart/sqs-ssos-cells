Special quasirandom structures (SQSs) and small sets of ordered structures (SSOSs) for random alloys on the
FCC, BCC and HCP lattices: the structures of the paper's table of recommended cells (Appendix).

FILES

  <name>.vasp      VASP POSCAR (VASP 5 format: species line, then counts; direct coordinates)
  <name>.str.out   ATAT str.out (identity coordinate system, so cell vectors and positions are Cartesian)
  <name>.cif       CIF, space group P1
  mendeleev_numbers.csv
                   element, Mendeleev number and atomic number of the 103 elements numbered in pymatgen's periodic
                   table (v2024.8.9), sorted by Mendeleev number: the order in which the species go on A, B, C, ...
  enumlib/struct_enum_<lattice>_<binary|ternary|quaternary|quinary>.out
                   the same structures in the struct_enum.out format of enumlib (https://github.com/msg-byu/enumlib);
                   its aux_src/makeStr.py writes the POSCARs:  python makeStr.py 1 <n> -input <file>

  Names: <sqs or ssos>_<lattice>_<N>atoms_<contents>, with N the number of atoms and the contents the number of atoms
  of each species, for example sqs_fcc_32atoms_A28B4 (FCC binary SQS at x = 1/8) and sqs_fcc_32atoms_A4B28 (the same
  cell at x = 7/8, with A and B exchanged). A structure of an SSOS carries its number in the set: ssos_hcp_2of3_10atoms_A5B5
  is structure 2 of the HCP binary SSOS of three at x = 1/2, and ssos_fcc_1of4_15atoms_A5B5C5 structure 1 of the FCC
  ternary SSOS of four. On FCC the paper recommends the 32-atom SQS at x = 1/8, 3/8, 5/8 and 7/8 and the 16-atom SQS at
  1/4, 1/2 and 3/4; the SQSs of the other size, which the paper also scores, are marked "SQS, other size" below.

SPECIES AND COMPOSITION

  The species carry the placeholder labels A, B, C, D and E. For a binary A(1-x)B(x), x is the fraction of B.
  The cell at 1 - x (5/8, 3/4, 7/8) is the cell at x with A and B exchanged, and it has its own files.
  For three to five species (equiatomic), assign the elements to A, B, C, ... in the order of increasing Mendeleev
  number: A is the element with the smallest Mendeleev number. The errors in the paper are for that assignment.
  Mendeleev numbers of the 29 elements of the paper (D. G. Pettifor, Solid State Commun. 51, 31 (1984); the values in
  pymatgen's periodic table, v2024.8.9, core/periodic_table.json, "Mendeleev no"; mendeleev_numbers.csv lists all 103
  elements that table numbers, in the same order):
    Sc 19, Y 25, Zr 49, Hf 50, Ti 51, Ta 52, Nb 53, V 54, W 55, Mo 56, Cr 57, Re 58, Tc 59, Ru 62, Os 63,
    Co 64, Rh 65, Ir 66, Ni 67, Pt 68, Pd 69, Au 70, Ag 71, Cu 72, Mg 73, Cd 75, Zn 76, Be 77, Al 80.
  Example: for Mo-Nb-Ta, A = Ta (52), B = Nb (53), C = Mo (56).

  An SSOS is used by computing the property (for example the energy per atom) of each of its structures and
  averaging with the weights given below; the weights sum to 1.

LATTICE AND LATTICE PARAMETER

  Atoms sit on the ideal sites of the parent lattice (unrelaxed). Lengths are in units of the lattice parameter a:
  set the scale factor on line 2 of the POSCAR to a in angstroms (ATAT: multiply the three coordinate-system lines
  at the top of str.out by a; CIF: multiply the three cell lengths by a).
    FCC: a is the cubic lattice constant; primitive vectors (0, 1/2, 1/2), (1/2, 0, 1/2), (1/2, 1/2, 0).
    BCC: a is the cubic lattice constant; primitive vectors (-1/2, 1/2, 1/2), (1/2, -1/2, 1/2), (1/2, 1/2, -1/2).
    HCP: a is the in-plane lattice constant; a1 = (1, 0, 0), a2 = (-1/2, sqrt(3)/2, 0), a3 = (0, 0, c/a) with the
         ideal c/a = sqrt(8/3) = 1.632993; two atoms per primitive cell, at 0 and at (1/3, 2/3, 1/2) in units of
         a1, a2, a3 (Cartesian (0, 1/sqrt(3), c/2)). For another c/a, multiply the z components of the three cell
         vectors in the POSCAR by (c/a)/sqrt(8/3).
  The cells in the files are Minkowski reduced (as in makeStr.py) and right handed; their vectors are
  related to the HNF cell A*H below by a change of basis, with the same atoms.

COMPACT DESCRIPTION

  Each structure is a supercell of the parent lattice given by
    H = [a 0 0; b c 0; d e f], the Hermite normal form of G. L. W. Hart and R. W. Forcade, Phys. Rev. B 77,
        224115 (2008), listed as "a b c d e f": the supercell vectors are the columns of A*H, where the columns of
        A are the primitive vectors above;
    a labeling: one character per site, 0 = A, 1 = B, 2 = C, ..., in the site order of enumlib's struct_enum.out
        and makeStr.py. Site z (integer coordinates over the primitive vectors) on basis atom i (0-based; HCP has
        i = 0, 1) is character number i*n + g1*S2*S3 + g2*S3 + g3 (0-based) of the string, where n = det H,
        (g1, g2, g3) = (L z) mod (S1, S2, S3), and L H R = diag(S1, S2, S3) is the Smith normal form that enumlib
        computes (subroutine SmithNormalForm in symlib/src/rational_mathematics.f90). The struct_enum.out files
        give S and L ("Left transform", row by row) of every structure, so makeStr.py needs nothing else.

STRUCTURES

  (name, lattice, composition, structure and SSOS weight, number of atoms N, HNF a b c d e f, labeling, file and
  structure number in enumlib/)

  sqs_fcc_16atoms_A14B2              FCC  x = 1/8    SQS, other size        N = 16  1 0 1 1 4 16    0000000000000011                  enumlib/struct_enum_fcc_binary.out #1
  sqs_fcc_16atoms_A2B14              FCC  x = 7/8    SQS, other size        N = 16  1 0 1 1 4 16    1111111111111100                  enumlib/struct_enum_fcc_binary.out #2
  sqs_fcc_16atoms_A12B4              FCC  x = 1/4    SQS                    N = 16  1 0 1 1 6 16    0000010001000011                  enumlib/struct_enum_fcc_binary.out #3
  sqs_fcc_16atoms_A4B12              FCC  x = 3/4    SQS                    N = 16  1 0 1 1 6 16    1111101110111100                  enumlib/struct_enum_fcc_binary.out #4
  sqs_fcc_16atoms_A10B6              FCC  x = 3/8    SQS, other size        N = 16  1 0 1 1 4 16    0000100000101111                  enumlib/struct_enum_fcc_binary.out #5
  sqs_fcc_16atoms_A6B10              FCC  x = 5/8    SQS, other size        N = 16  1 0 1 1 4 16    1111011111010000                  enumlib/struct_enum_fcc_binary.out #6
  sqs_fcc_16atoms_A8B8               FCC  x = 1/2    SQS                    N = 16  1 0 2 2 0 8     1000010100101111                  enumlib/struct_enum_fcc_binary.out #7
  sqs_fcc_32atoms_A28B4              FCC  x = 1/8    SQS                    N = 32  1 0 2 3 10 16   00110001000000001000000000000000  enumlib/struct_enum_fcc_binary.out #8
  sqs_fcc_32atoms_A4B28              FCC  x = 7/8    SQS                    N = 32  1 0 2 3 10 16   11001110111111110111111111111111  enumlib/struct_enum_fcc_binary.out #9
  sqs_fcc_32atoms_A24B8              FCC  x = 1/4    SQS, other size        N = 32  1 0 1 2 26 32   10001000110100110000100000000000  enumlib/struct_enum_fcc_binary.out #10
  sqs_fcc_32atoms_A8B24              FCC  x = 3/4    SQS, other size        N = 32  1 0 1 2 26 32   01110111001011001111011111111111  enumlib/struct_enum_fcc_binary.out #11
  sqs_fcc_32atoms_A20B12             FCC  x = 3/8    SQS                    N = 32  1 0 1 3 17 32   11001001100010101110010100000000  enumlib/struct_enum_fcc_binary.out #12
  sqs_fcc_32atoms_A12B20             FCC  x = 5/8    SQS                    N = 32  1 0 1 3 17 32   00110110011101010001101011111111  enumlib/struct_enum_fcc_binary.out #13
  sqs_fcc_32atoms_A16B16             FCC  x = 1/2    SQS, other size        N = 32  1 0 1 3 27 32   11010011111101000110011101000000  enumlib/struct_enum_fcc_binary.out #14
  sqs_bcc_16atoms_A14B2              BCC  x = 1/8    SQS                    N = 16  1 0 1 2 3 16    0000000000000101                  enumlib/struct_enum_bcc_binary.out #1
  sqs_bcc_16atoms_A2B14              BCC  x = 7/8    SQS                    N = 16  1 0 1 2 3 16    1111111111111010                  enumlib/struct_enum_bcc_binary.out #2
  sqs_bcc_16atoms_A12B4              BCC  x = 1/4    SQS                    N = 16  1 0 1 2 3 16    0000000001010011                  enumlib/struct_enum_bcc_binary.out #3
  sqs_bcc_16atoms_A4B12              BCC  x = 3/4    SQS                    N = 16  1 0 1 2 3 16    1111111110101100                  enumlib/struct_enum_bcc_binary.out #4
  sqs_bcc_16atoms_A10B6              BCC  x = 3/8    SQS                    N = 16  1 0 1 2 3 16    0000010001111001                  enumlib/struct_enum_bcc_binary.out #5
  sqs_bcc_16atoms_A6B10              BCC  x = 5/8    SQS                    N = 16  1 0 1 2 3 16    1111101110000110                  enumlib/struct_enum_bcc_binary.out #6
  sqs_bcc_16atoms_A8B8               BCC  x = 1/2    SQS                    N = 16  1 0 2 5 0 8     0001101100100111                  enumlib/struct_enum_bcc_binary.out #7
  sqs_hcp_16atoms_A8B8               HCP  x = 1/2    SQS                    N = 16  1 0 2 1 3 4     0000101111001011                  enumlib/struct_enum_hcp_binary.out #1
  sqs_hcp_32atoms_A28B4              HCP  x = 1/8    SQS                    N = 32  1 0 1 3 6 16    10000000001000000000000000010001  enumlib/struct_enum_hcp_binary.out #2
  sqs_hcp_32atoms_A4B28              HCP  x = 7/8    SQS                    N = 32  1 0 1 3 6 16    01111111110111111111111111101110  enumlib/struct_enum_hcp_binary.out #3
  sqs_hcp_32atoms_A24B8              HCP  x = 1/4    SQS                    N = 32  1 0 1 2 5 16    10000010001000000000001010000111  enumlib/struct_enum_hcp_binary.out #4
  sqs_hcp_32atoms_A8B24              HCP  x = 3/4    SQS                    N = 32  1 0 1 2 5 16    01111101110111111111110101111000  enumlib/struct_enum_hcp_binary.out #5
  sqs_hcp_32atoms_A20B12             HCP  x = 3/8    SQS                    N = 32  2 0 2 1 1 4     00000010001000111000010100101111  enumlib/struct_enum_hcp_binary.out #6
  sqs_hcp_32atoms_A12B20             HCP  x = 5/8    SQS                    N = 32  2 0 2 1 1 4     11111101110111000111101011010000  enumlib/struct_enum_hcp_binary.out #7
  ssos_hcp_2of3_10atoms_A5B5         HCP  x = 1/2    SSOS 2, w = 0.334      N = 10  1 0 1 1 1 5     0001100111                        enumlib/struct_enum_hcp_binary.out #8
  ssos_hcp_1of3_16atoms_A8B8         HCP  x = 1/2    SSOS 1, w = 0.516      N = 16  1 0 2 1 3 4     0000101111001011                  enumlib/struct_enum_hcp_binary.out #9
  ssos_hcp_3of3_18atoms_A9B9         HCP  x = 1/2    SSOS 3, w = 0.150      N = 18  1 2 3 1 0 3     001001010110011110                enumlib/struct_enum_hcp_binary.out #10
  sqs_fcc_12atoms_A4B4C4             FCC  3 species  SQS                    N = 12  1 0 1 1 2 12    000122201112                      enumlib/struct_enum_fcc_ternary.out #1
  ssos_fcc_1of4_15atoms_A5B5C5       FCC  3 species  SSOS 1, w = 0.416006   N = 15  1 0 1 1 4 15    222120201010011                   enumlib/struct_enum_fcc_ternary.out #2
  ssos_fcc_2of4_12atoms_A4B4C4       FCC  3 species  SSOS 2, w = 0.242447   N = 12  1 0 1 1 6 12    111020122200                      enumlib/struct_enum_fcc_ternary.out #3
  ssos_fcc_3of4_12atoms_A4B4C4       FCC  3 species  SSOS 3, w = 0.206365   N = 12  1 0 1 2 9 12    000012112122                      enumlib/struct_enum_fcc_ternary.out #4
  ssos_fcc_4of4_15atoms_A5B5C5       FCC  3 species  SSOS 4, w = 0.135182   N = 15  1 0 1 1 5 15    000210111222201                   enumlib/struct_enum_fcc_ternary.out #5
  sqs_bcc_15atoms_A5B5C5             BCC  3 species  SQS                    N = 15  1 0 1 2 7 15    020212101022101                   enumlib/struct_enum_bcc_ternary.out #1
  ssos_bcc_1of4_12atoms_A4B4C4       BCC  3 species  SSOS 1, w = 0.382778   N = 12  1 0 1 3 4 12    001112202102                      enumlib/struct_enum_bcc_ternary.out #2
  ssos_bcc_2of4_15atoms_A5B5C5       BCC  3 species  SSOS 2, w = 0.317956   N = 15  1 0 1 2 7 15    110020212110202                   enumlib/struct_enum_bcc_ternary.out #3
  ssos_bcc_3of4_15atoms_A5B5C5       BCC  3 species  SSOS 3, w = 0.153185   N = 15  1 0 1 2 7 15    221101020221010                   enumlib/struct_enum_bcc_ternary.out #4
  ssos_bcc_4of4_15atoms_A5B5C5       BCC  3 species  SSOS 4, w = 0.146080   N = 15  1 0 1 3 14 15   110002221020112                   enumlib/struct_enum_bcc_ternary.out #5
  sqs_hcp_24atoms_A8B8C8             HCP  3 species  SQS                    N = 24  1 0 1 2 3 12    110012120222122011000102          enumlib/struct_enum_hcp_ternary.out #1
  ssos_hcp_1of4_30atoms_A10B10C10    HCP  3 species  SSOS 1, w = 0.296128   N = 30  1 0 1 2 5 15    220101002112110100210202021212    enumlib/struct_enum_hcp_ternary.out #2
  ssos_hcp_2of4_24atoms_A8B8C8       HCP  3 species  SSOS 2, w = 0.170047   N = 24  1 0 1 1 5 12    222110022110210101002201          enumlib/struct_enum_hcp_ternary.out #3
  ssos_hcp_3of4_30atoms_A10B10C10    HCP  3 species  SSOS 3, w = 0.385967   N = 30  1 0 1 2 5 15    111202102220200111021010122002    enumlib/struct_enum_hcp_ternary.out #4
  ssos_hcp_4of4_30atoms_A10B10C10    HCP  3 species  SSOS 4, w = 0.147858   N = 30  1 0 1 2 4 15    110102102002222122210011001012    enumlib/struct_enum_hcp_ternary.out #5
  sqs_fcc_12atoms_A3B3C3D3           FCC  4 species  SQS                    N = 12  1 0 1 2 9 12    220111303023                      enumlib/struct_enum_fcc_quaternary.out #1
  ssos_fcc_1of4_16atoms_A4B4C4D4     FCC  4 species  SSOS 1, w = 0.243894   N = 16  1 0 2 2 0 8     2231102001313023                  enumlib/struct_enum_fcc_quaternary.out #2
  ssos_fcc_2of4_16atoms_A4B4C4D4     FCC  4 species  SSOS 2, w = 0.352977   N = 16  1 1 4 3 0 4     1113103332002202                  enumlib/struct_enum_fcc_quaternary.out #3
  ssos_fcc_3of4_16atoms_A4B4C4D4     FCC  4 species  SSOS 3, w = 0.176633   N = 16  1 0 2 3 4 8     1123120323302001                  enumlib/struct_enum_fcc_quaternary.out #4
  ssos_fcc_4of4_16atoms_A4B4C4D4     FCC  4 species  SSOS 4, w = 0.226495   N = 16  1 1 2 1 4 8     1133012013032220                  enumlib/struct_enum_fcc_quaternary.out #5
  sqs_bcc_16atoms_A4B4C4D4           BCC  4 species  SQS                    N = 16  1 0 2 3 2 8     3303012032221110                  enumlib/struct_enum_bcc_quaternary.out #1
  ssos_bcc_1of4_16atoms_A4B4C4D4     BCC  4 species  SSOS 1, w = 0.411499   N = 16  1 0 2 5 0 8     3300032031112212                  enumlib/struct_enum_bcc_quaternary.out #2
  ssos_bcc_2of4_16atoms_A4B4C4D4     BCC  4 species  SSOS 2, w = 0.306109   N = 16  1 0 2 5 0 8     0021302102213133                  enumlib/struct_enum_bcc_quaternary.out #3
  ssos_bcc_3of4_16atoms_A4B4C4D4     BCC  4 species  SSOS 3, w = 0.194066   N = 16  1 0 2 5 2 8     3321020030112213                  enumlib/struct_enum_bcc_quaternary.out #4
  ssos_bcc_4of4_16atoms_A4B4C4D4     BCC  4 species  SSOS 4, w = 0.088325   N = 16  1 0 1 6 12 16   1133033102222100                  enumlib/struct_enum_bcc_quaternary.out #5
  sqs_hcp_32atoms_A8B8C8D8           HCP  4 species  SQS                    N = 32  1 2 8 1 1 2     33120033020031022212321001231113  enumlib/struct_enum_hcp_quaternary.out #1
  ssos_hcp_1of4_32atoms_A8B8C8D8     HCP  4 species  SSOS 1, w = 0.291645   N = 32  2 0 2 1 1 4     33232201111001221203311033230002  enumlib/struct_enum_hcp_quaternary.out #2
  ssos_hcp_2of4_32atoms_A8B8C8D8     HCP  4 species  SSOS 2, w = 0.186085   N = 32  1 0 2 2 1 8     22203203312322001330111021313010  enumlib/struct_enum_hcp_quaternary.out #3
  ssos_hcp_3of4_28atoms_A7B7C7D7     HCP  4 species  SSOS 3, w = 0.296151   N = 28  1 0 1 2 4 14    1130123012031023310322320201      enumlib/struct_enum_hcp_quaternary.out #4
  ssos_hcp_4of4_20atoms_A5B5C5D5     HCP  4 species  SSOS 4, w = 0.226118   N = 20  1 2 5 0 1 2     00310022113121023233              enumlib/struct_enum_hcp_quaternary.out #5
  sqs_fcc_15atoms_A3B3C3D3E3         FCC  5 species  SQS                    N = 15  1 0 1 2 9 15    231410023140243                   enumlib/struct_enum_fcc_quinary.out #1
  ssos_fcc_1of4_15atoms_A3B3C3D3E3   FCC  5 species  SSOS 1, w = 0.343968   N = 15  1 0 1 2 10 15   222413134140300                   enumlib/struct_enum_fcc_quinary.out #2
  ssos_fcc_2of4_15atoms_A3B3C3D3E3   FCC  5 species  SSOS 2, w = 0.247161   N = 15  1 0 1 1 5 15    332021244030411                   enumlib/struct_enum_fcc_quinary.out #3
  ssos_fcc_3of4_15atoms_A3B3C3D3E3   FCC  5 species  SSOS 3, w = 0.218310   N = 15  1 0 1 1 5 15    224041433020311                   enumlib/struct_enum_fcc_quinary.out #4
  ssos_fcc_4of4_15atoms_A3B3C3D3E3   FCC  5 species  SSOS 4, w = 0.190561   N = 15  1 0 1 1 3 15    440203031221413                   enumlib/struct_enum_fcc_quinary.out #5
  sqs_bcc_15atoms_A3B3C3D3E3         BCC  5 species  SQS                    N = 15  1 0 1 3 4 15    001024422433311                   enumlib/struct_enum_bcc_quinary.out #1
  ssos_bcc_1of4_10atoms_A2B2C2D2E2   BCC  5 species  SSOS 1, w = 0.348396   N = 10  1 0 1 5 8 10    0221313404                        enumlib/struct_enum_bcc_quinary.out #2
  ssos_bcc_2of4_10atoms_A2B2C2D2E2   BCC  5 species  SSOS 2, w = 0.333172   N = 10  1 0 1 1 3 10    0032112443                        enumlib/struct_enum_bcc_quinary.out #3
  ssos_bcc_3of4_15atoms_A3B3C3D3E3   BCC  5 species  SSOS 3, w = 0.193456   N = 15  1 0 1 2 5 15    111024432203304                   enumlib/struct_enum_bcc_quinary.out #4
  ssos_bcc_4of4_10atoms_A2B2C2D2E2   BCC  5 species  SSOS 4, w = 0.124976   N = 10  1 0 1 5 8 10    0331414202                        enumlib/struct_enum_bcc_quinary.out #5
  sqs_hcp_30atoms_A6B6C6D6E6         HCP  5 species  SQS                    N = 30  1 2 5 1 1 3     334041200101442120234114330223    enumlib/struct_enum_hcp_quinary.out #1
  ssos_hcp_1of4_30atoms_A6B6C6D6E6   HCP  5 species  SSOS 1, w = 0.350405   N = 30  1 2 3 1 4 5     112031413014210230432243400423    enumlib/struct_enum_hcp_quinary.out #2
  ssos_hcp_2of4_20atoms_A4B4C4D4E4   HCP  5 species  SSOS 2, w = 0.358479   N = 20  1 2 5 0 0 2     31132100432430421042              enumlib/struct_enum_hcp_quinary.out #3
  ssos_hcp_3of4_20atoms_A4B4C4D4E4   HCP  5 species  SSOS 3, w = 0.127707   N = 20  1 0 2 2 2 5     43321112104032043420              enumlib/struct_enum_hcp_quinary.out #4
  ssos_hcp_4of4_30atoms_A6B6C6D6E6   HCP  5 species  SSOS 4, w = 0.163409   N = 30  1 0 3 2 1 5     400002131243121334340232424101    enumlib/struct_enum_hcp_quinary.out #5
