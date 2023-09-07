Number systems use a base.
The base will tell us the value of Nth additional digit (base 10 = 10^n, base 2 = 2^n, etc)
Binary runs base 2, hexadecimal 16.
Hexadecimal uses more numbers than we've made, so it uses letters (A, B, C, D, E, F)
Chars can be lower or upper

In binary each char is 4-bit. So converting hex : binary => 3A : 0011 1011
Word is a unit of data w/ a defined bit length. It recently shifted from 32-bit to 64-bit.
In a word, the right most is called the least significant bit and the left most is the most significant bit.

To define negatives, the significant bit is (1) and to define positives, the sig bit is (0)

Zero Extension - Adding zeroes to the left side to meet bit version
Sign Extension - To convert a 16-bit to 32-bit, we just need to copy the sign bit 16 times on to the left

Apparently we use base10 (decimal) because we have 10 fingers. Even if its not computationally efficient.

Use numberals and the lowercase alphabet gives use base 36, and including uppercase we get to base 62