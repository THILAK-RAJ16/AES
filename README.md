# EX8 (1)

```text
EX-8-ADVANCED-ENCRYPTION-STANDARD ALGORITHM
NAME:THILAK RAJ . P(212224040353)
DATE:17/11/2026
Aim:
To use Advanced Encryption Standard (AES) Algorithm for a practical application like URL Encryption.
ALGORITHM:
AES is based on a design principle known as a substitution–permutation. AES does not use a Feistel network like DES, it uses variant of Rijndael. It has a fixed block size of 128 bits, and a key size of 128, 192, or 256 bits. AES operates on a 4 × 4 column-major order array of bytes, termed the state.
PROGRAM:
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
OUTPUT:
RESULT:
Thus, the C program for encryption and decryption was executed successfully with user input.
```

## Sample output

![Sample output](images/output.svg)

*Illustrative sample run; the supplied PDF did not include an output screenshot.*
