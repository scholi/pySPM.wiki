Welcome to the pySPM wiki!

pySPM is a python library to handle SPM data. It can read xml fileformat for the moment, but you can import RAW data from any other source and then handle the data with this library.

# Documentation

See https://github.com/scholi/pySPM/blob/master/doc/pySPM%20Documentation.ipynb

# Fileformat

![ITStrF01 fileformat](https://github.com/scholi/pySPM/blob/master/doc/ITStrF01.svg)

## Supplementary infos

N is usually the number of children. It was found that some block have children with N=0. In this special case, the number of children can be read by "nums" in the value-header.

The blocks after "nums" (green+a+b+c+d+e) are all equal to 0 if there is no Next Block.