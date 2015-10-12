Intro
---
Zlib/Make-dht is a slightly modified version of the Zlib library.  You supply the literal/length and distance symbol frequencies.  Make-dht produces a Huffman table that deflate() would have inserted in the Deflate block.
We introduced a new zlib function, deflate_make_dht(). Also provided sample code in examples/makedht.c

Why and who needs this function?
---
+ If you are studying Zlib.
+ If you are debugging your own inflate function, implemented in software or hardware, and want to test it with various huffman tables.

How to use it?
---
Clone the make-dht branch of zlib:

    git clone https://github.com/abalib/zlib
    git checkout make-dht

Follow the zlib README instructions.

    cd to zlib root directory
    ./configure
    make
    cd examples
    cc -O -I.. -o makedht  makedht.c ../libz.a

Usage example:

    ./makedht jabber1.lzcount jabber1.dht

More details on usage are found in the makedht.c comments.
