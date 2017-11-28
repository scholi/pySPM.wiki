Welcome to the pySPM wiki!

pySPM is a python library to handle SPM data. It can read xml fileformat for the moment, but you can import RAW data from any other source and then handle the data with this library.

# Documentation

See https://github.com/scholi/pySPM/blob/master/doc/pySPM%20Documentation.ipynb

# Fileformat

The fileformat ITStrF01 is composed by 8-bytes forming the word "ITStrF01" followed by an unknown number of blocks of unknown size. The size can be found in the header of each block. The blocks form a filesystem type where the first block is "root" and its value is a list of children's block. The leaf-blocks are of type 0019000000 or 8019000000 and contains data.

![ITStrF01 fileformat](https://github.com/scholi/pySPM/blob/master/doc/ITStrF01.svg)

## Supplementary infos

N is usually the number of children. It was found that some block have children with N=0. In this special case, the number of children can be read by "nums" in the value-header.

The blocks after "nums" (green+a+b+c+d+e) are all equal to 0 if there is no Next Block. Otherwise it gives information about NextBlock. It's why the "green" block can only have value of 00 00 00 00 00 or 03 19 00 00 00. c will tell how many children are present in the Next-Block. d seems to be in the same range as the size, but not exactly equal to it. We don't use those information as it's redundant and those can be read in the header of the Next-Block.