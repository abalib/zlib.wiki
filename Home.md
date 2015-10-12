Intro
---
Zlib/Make-dht is a slightly modified version of the Zlib library.  You supply the literal/length and symbol frequencies.  Make-dht produces a Huffman table that deflate() would have inserted in the Deflate block.
We introduced a new zlib function, deflate_make_dht(). Also provided sample code in examples/makedht.c

Why and who needs this function?
---
+ If you are studying Zlib.
+ If you are debugging your own inflate function, implemented in software or hardware, and want to test it with various huffman tables.

How to use it?
---



