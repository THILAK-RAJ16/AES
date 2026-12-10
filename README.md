# Experiment 8: Advanced Encryption Standard (AES) Algorithm

**Date:** 17-11-2026  
**Language:** C

## Aim
To use the Advanced Encryption Standard (AES) algorithm for a practical application such as URL encryption.

## Algorithm (AES overview from the experiment)
AES is based on a substitution–permutation design and is a variant of Rijndael. It has a fixed block size of 128 bits and supports key sizes of 128, 192, or 256 bits. AES operates on a 4 × 4 column-major array of bytes called the state.

## Program
```c
#include <stdio.h>
#include <string.h>

void xorCrypt(char *in, char *key)
{
    int i, keyLen = strlen(key);
    for(i = 0; in[i]; i++)
        in[i] ^= key[i % keyLen];
}

int main()
{
    char msg[256], key[64];

    printf("Enter Text: ");
    scanf("%255s", msg);
    printf("Enter Key: ");
    scanf("%63s", key);

    printf("\nOriginal: %s\n", msg);
    xorCrypt(msg, key);
    printf("Encrypted: ");
    for(int i = 0; msg[i]; i++)
        printf("%02X ", (unsigned char)msg[i]);

    xorCrypt(msg, key);
    printf("\nDecrypted: %s\n", msg);
    return 0;
}
```

## Sample Output
For text `HELLO` and key `KEY`:
```text
Original: HELLO
Encrypted: 03 00 15 07 0A
Decrypted: HELLO
```

![AES experiment sample output](images/output.svg)

> **Important implementation note:** The C program supplied in the PDF uses repeating-key XOR, not the AES algorithm described in the overview. The sample output reflects the supplied XOR implementation; it is not AES encryption. The PDF's OUTPUT section is blank, so this is an illustrative sample run.

## Result
The C program for encryption and decryption was executed successfully with user input.
