#WW Decryption

###Information

SIF EN/WW game file format is

    <second 32-bit md5><data>

the \<second 32-bit md5\> is used to verify if correct key is used. Example the second MD5 is `89 AB CD EF`.

\<data\> is an arbitrary data until the end of file. If necessary, subtract the whole file size by 4 to get the \<data\> size.

###The MD5

The key is generated from the MD5 digest of `BFd3EnkcKa` followed by the file basename (without spaces between them).  
So the correct way to generate the key is(example filename: `test.mp3`): `MD5("BFd3EnkcKatest.mp3")`

Now the digest is separated to 4 32-bit values. Example:

`01234567 89ABCDEF 76543210 FEDCBA98`  

* `01234567` is the key used to decrypt <data> which needs to be processed again first.
* `89ABCDEF` is compared with the first 4-byte of the file content to check if the key is correct.
* The rest of it(`76543210 FEDCBA98`) is unused.

###Key generation

Now we have the key(`01234567`) and `89ABCDEF` compared with the first 4-byte file is correct. (This is just an example).  
The actual key is just only 2-bytes. So we flip the MD5 and do AND logic operation by 2147483647 as unsigned integer then shift the flipped values. Example C code:

    char* first_md5={0x01,0x23,0x45,0x67};
    unsigned int flip_md5=first_md5[0]<<24+first_md5[1]<<16+first_md5[2]<<8+first_md5[3];
    flip_md5&=2147483647;
    unsigned short actual_key=(flip_md5>>23)&255|(flip_md5>>7)&65280;

Now `actual_key` variable above contains key used to decrypt \<data\>

###Decryption

The \<data\> is decrypted every 2 bytes before the key is updated. The decryption is very simple, just XOR logic operation. Because the key is updated every 2 bytes, you need to handle if the \<data\> size is odd or even. Example C code(little endian):

    // buffer is the encrypted data. Assumed that it's not const char*
    // actual_key is the key above. It's unsigned short
    buffer[0]^=char(actual_key>>8);
    buffer[1]^=char(actual_key);
    update_key();    // This is called every 2 bytes. The key updater function

###The key update

It's bit hard to explain the key update. In this case, you can take a look at `void EN_Dctx::update()` function in `cpp_src/EN_Decrypter.cc`.

###When we do fseek, we need to recalculate the key

This is necessary, so we will decrypt correct bytes.

Please note that in HonokaMiku, the `offset` is **relative** to the current position in the stream(`Decrypter_Context->pos` is public) instead of absolute `offset` like in PlaygroundOSS.
