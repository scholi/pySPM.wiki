# Key/values

ITStrF01 fileformat used blocks of Type 00 in order to store data. Sometime those data are in the form of a key/value pair and is stored as follow:

```
UINT32 | UINT32 |  UINT32  |  UINT32 |   UINT32   |  UTF16   | UINT16 |   INT64   |    FLOAT64  |
   a   |   b    |  length1 | length2 | key-length | key-name |    c   | INT value | FLOAT value | 

      UINT32        |    UTF16     | 13 × BYTES```
String-Value length | String Value | Unknown