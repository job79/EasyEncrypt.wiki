### Welcome to the EasyEncrypt wiki!
First download the [nuget package](https://www.nuget.org/packages/EasyEncrypt/) and add the namespace "EasyEncrypt".

### Getting started
Example of encrypting a string or byte[] with Aes encryption:
```cs
string EncryptedString = new Encryption(Aes.Create(), PASSWORD, SALT).Encrypt(INPUT);//1
string EncryptedString = new Encryption(Aes.Create(), KEYSIZE, PASSWORD, SALT).Encrypt(INPUT);//2

//Don't work with a byte[]
string EncryptedString = new Encryption(Aes.Create(), PASSWORD, SALT).Encrypt(INPUT, Encoding.Unicode);//3
```
PASSWORD is the password used to create the key.

SALT is used for making the generated key more random.

KEYSIZE is the size of the key in bits. Example 1 takes the keysize from the algorithm.
In example 3 we using Unicode for decoding the string instead of UTF8(Default).

Example of decrypting a string or byte[] with Aes encryption:
```cs
string DecryptedString = new Encryption(Aes.Create(), PASSWORD, SALT).Decrypt(ENCRYPTED_INPUT);//1
string DecryptedString = new Encryption(Aes.Create(), KEYSIZE, PASSWORD, SALT).Decrypt(ENCRYPTED_INPUT);//2

//Don't work with a byte[]
string DecryptedString = new Encryption(Aes.Create(), PASSWORD, SALT).Decrypt(ENCRYPTED_INPUT,Encoding.Unicode);//3
```
When decrypting the PASSWORD, SALT and KEYSIZE need to be the same for generating the same key.

### More advanced
Encrypting with an already created key:
```cs
Encryption EasyEncryption = new Encryption(Aes.Create(), Encryption.CreateKey(KEYSIZE, PASSWORD, SALT));
Encryption EasyEncryption = new Encryption(Aes.Create(), Encryption.CreateKey(ALGORITHM, PASSWORD, SALT));
```

Example of encrypting/decrypting with the other algorithms:
```cs
EncryptedString = new Encryption(TripleDES.Create(), PASSWORD, SALT).Encrypt(INPUT);
DecryptedString = new Encryption(TripleDES.Create(), PASSWORD, SALT).Decrypt(ENCRYPTED_INPUT);

EncryptedString = new Encryption(DES.Create(), PASSWORD, SALT).Encrypt(INPUT);
DecryptedString = new Encryption(DES.Create(), PASSWORD, SALT).Decrypt(ENCRYPTED_INPUT);

EncryptedString = new Encryption(RC2.Create(), PASSWORD, SALT).Encrypt(INPUT);
DecryptedString = new Encryption(RC2.Create(), PASSWORD, SALT).Decrypt(ENCRYPTED_INPUT);

EncryptedString = new Encryption(Rijndael.Create(), PASSWORD, SALT).Encrypt(INPUT);
DecryptedString = new Encryption(Rijndael.Create(), PASSWORD, SALT).Decrypt(ENCRYPTED_INPUT);
```

Encrypting with an already configured algorithm:
```cs
SymmetricAlgorithm Algorithm = Aes.Create();
Algorithm.Key = Encryption.CreateKey(Algorithm,PASSWORD,SALT);
Encryption EasyEncryption = new Encryption(Algorithm);

EncryptedString = EasyEncryption.Encrypt(INPUT);
DecryptedString = EasyEncryption.Decrypt(ENCRYPTED_INPUT);
```

### File encryption.
The fileEncryption class constructors are the same as the constructors for the Encryption class.

Example of encrypting decrypting a file:
```cs
FileEncryption EasyEncryption = new FileEncryption(Aes.Create(),PASSWORD,SALT);
EasyEncryption.Encrypt(INPUTFILE1,OUTPUTFILE1);
EasyEncryption.Encrypt(INPUTFILE2, OUTPUTFILE2);
```
INPUTFILE1 is the location of the file to encrypt.
OUTPUTFILE1 is the location where to save the encrypted file.

INPUTFILE2 is the location of the encrypted file.
OUTPUTFILE2 is the location where to save the decrypted file.

### Overloads of all functions
Overloads of the constructor:
```cs
Encryption(SymmetricAlgorithm Algorithm)
Encryption(SymmetricAlgorithm Algorithm, byte[] Key)
Encryption(SymmetricAlgorithm Algorithm, string Password, string Salt, int Iterations = 10000)
Encryption(SymmetricAlgorithm Algorithm, int KeySize, string Password, string Salt, int Iterations = 10000)
```
Overloads of the CreateKey method(NOTE, THIS METHOD IS STATIC):
```cs
static byte[] CreateKey(int KeySize, string Password, string Salt, int Iterations = 10000)
static byte[] CreateKey(SymmetricAlgorithm Algorithm, string Password, string Salt, int Iterations = 10000)
```
Overloads of the Encryption functions:
```cs
string Encrypt(string Text)
string Encrypt(string Text, Encoding Encoder)
byte[] Encrypt(byte[] Data)

string Decrypt(string Text)
string Decrypt(string Text, Encoding Encoder)
byte[] Decrypt(byte[] Data)

byte[] GetKey()
```
Overloads of the FileEncryption functions:
```cs
Encrypt(string InputFile, string OutputFile, int BufferSize = 1048576)
Decrypt(string InputFile, string OutputFile, int BufferSize = 1048576)

byte[] GetKey()
```