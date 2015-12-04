#JP Decryption

###Information

SIF JP game file format is

    <second 3-byte md5 passed in NOT logic> <start of <data>+4> 00 00 00 00 00 00 <unknown> <key table index> 00 00 00 00 <data>

Actually there's 3 methods to decrypt the game files, but I only explain the last method, which is this (and used to decrypt the game files).

\<second 3-byte md5\> example is `76 54 32`  
\<start of data\> always 12, so 12+4 = 16; that means the header size is 16 bytes.  
\<unknown\>, as it's name, it's unknown byte. It's unknown how it's used but it always below 32.  
\<key table index\> is the key of the encrypted file.  
\<data\> is arbitrary data. Always starts at index 16.

###The MD5

The \<second 3-byte md5\> is generated from the MD5 digest of `Hello` followed by the file basename (without spaces between them).

The correct method to generate it is `MD5("Hellotest.mp3")` where `test.mp3` is the file basename.

The digest is separated to 4 32-bit values(same as WW).

`01234567 89ABCDEF 76543210 FEDCBA98`  

* 89ABCDEF is used to check if the file is encrypted. It needs to be passed to logic NOT operation first, so the output of it is `76543210` and `10`(the last) is unused.
* Also, the rest of it is unused

###Key generation

We have the \<second 3-byte md5\>(`76 54 32`) now and we compare it with the first 3-bytes of the file contents is correct (It's just an example).  
The actual key is stored in Key Tables. Luckily, I've been extracted those keytables from the SIF internal library in the APK. Take a look at [cpp_src/JP_Decrypter.cc Line 15](/MikuAuahDark/HonokaMiku/blob/main/cpp_src/JP_Decrypter.cc#L15) for the key tables.

So to get the key for the decryption, we modulate \<key table index\> by 64 and use that to index the `keyTables` variable in `JP_Decrypter.cc`. Afterwards, only take the last byte and discard the others(RSHIFT 24), but create a separate variable to save the all values, we need it. This is the C code example

    unsinged int processing_key=keyTables[key_table_index&63];
    unsigned short actual_key=processing_key>>24; // x AND 63 = x % 64 actually.

Simpler than WW decryption.

###Decryption

The \<data\> is decrypted every byte, then update the key. Same as WW, the decryption is only XOR logic operation, and this is even simpler, because we only need to decrypt it byte-per-byte, you don't need to care if \<data\> size is odd or even. Example C code

    // buffer is the encrypted data. Assumed that it's not const char*
    // actual_key is the key above. It's unsigned short
    buffer[0]^=char(actual_key);
    updateKey(); // It's called after everytime you XOR a byte in the buffer.

###The key update

To update the key, multiply `processing_key` by 214013 then add it by 2531011. Afterwards, take the last byte(RSHIFT 24) for the `actual_key`. Example C code

    actual_key=(processing_key=processing_key*214013+2531011)>>24
    // The code below is same as above.
    // processing_key=processing_key*214013+2531011
    // actual_key=processing_key>>24

It's prefered to create the update key function as inline, because the key update calculation can be written in single line like above.

###Same as WW. If you do fseek, recalculate the key.

**IMO, JP Decryption is easier than WW decryption.**