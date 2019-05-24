### Welcome to the EasyEncrypt wiki!
First download the [nuget package](https://www.nuget.org/packages/EasyEncrypt/) and add the namespace "EasyEncrypt".

### Getting started
Example of encrypting a string or byte[] with Aes encryption:
```cs
string encryptedString = new Encryption(Aes.Create(), Password, Salt).Encrypt(Input);//1
string encryptedString = new Encryption(Aes.Create(), Keysize, Password, Salt).Encrypt(Input);//2

byte[] encryptedByteArray = new Encryption(Aes.Create(), Password, Salt).Encrypt(Input);//3
byte[] encryptedByteArray = new Encryption(Aes.Create(), Keysize, Password, Salt).Encrypt(Input);//4

//Only avaible for a string.
string EncryptedString = new Encryption(Aes.Create(), Password, Salt).Encrypt(Input, Encoding.Unicode);//5
```
Password is the password used to create the key.

Salt is used for making the generated key more random.

Keysize is the size of the key in bits. Example 1 detects the best keysize for the passed algorithm.
In example 5 we use Unicode for decoding the string instead of UTF8(Default).

Example of decrypting a string or byte[] with Aes encryption:
```cs
string decryptedString = new Encryption(Aes.Create(), Password, Salt).Decrypt(EncryptedInput);//1
string decryptedString = new Encryption(Aes.Create(), Keysize, Password, Salt).Decrypt(EncryptedInput);//2

byte[] decryptedString = new Encryption(Aes.Create(), Password, Salt).Decrypt(EncryptedInput);//3
byte[] decryptedString = new Encryption(Aes.Create(), Keysize, Password, Salt).Decrypt(EncryptedInput);//4

//Only avaible for a string.
string decryptedString = new Encryption(Aes.Create(), Password, Salt).Decrypt(EncryptedInput, Encoding.Unicode);//5
```
When decrypting, the Password Salt and Keysize need to be the same for generating the same key.

### More advanced
Encrypting with an already created key:
```cs
Encryption easyEncryption = new Encryption(Aes.Create(), Key);
Encryption easyEncryption = new Encryption(Aes.Create(), Encryption.CreateKey(Keysize, Password, Salt));
Encryption easyEncryption = new Encryption(Aes.Create(), Encryption.CreateKey(Algorithm, Password, Salt));
```

Example of encrypting/decrypting with the other algorithms:
```cs
encryptedString = new Encryption(TripleDES.Create(), Password, Salt).Encrypt(Input);
decryptedString = new Encryption(TripleDES.Create(), Password, Salt).Decrypt(EnryptedInput);

encryptedString = new Encryption(DES.Create(), Password, Salt).Encrypt(Input);
decryptedString = new Encryption(DES.Create(), Password, Salt).Decrypt(EnryptedInput);

encryptedString = new Encryption(RC2.Create(), Password, Salt).Encrypt(Input);
decryptedString = new Encryption(RC2.Create(), Password, Salt).Decrypt(EnryptedInput);

encryptedString = new Encryption(Rijndael.Create(), Password, Salt).Encrypt(Input);
decryptedString = new Encryption(Rijndael.Create(), Password, Salt).Decrypt(EnryptedInput);
```

Encrypting with an already configured algorithm:
```cs
SymmetricAlgorithm algorithm = Aes.Create();
algorithm.Key = Encryption.CreateKey(algorithm,Password,Salt);
Encryption easyEncryption = new Encryption(algorithm);

encryptedString = easyEncryption.Encrypt(Input);
decryptedString = easyEncryption.Decrypt(EncryptedInput);
```

### File encryption.
The fileEncryption class constructors are the same as the constructors for the Encryption class.

Example of encrypting and decrypting a file:
```cs
FileEncryption easyEncryption = new FileEncryption(Aes.Create(),PASSWORD,SALT);
easyEncryption.Encrypt(InputFile1,OutputFile1);
easyEncryption.Decrypt(InputFile2, OutputFile2);
```
InputFile1 is the location of the file to encrypt.
OutputFile1 is the location where to save the encrypted file.

InputFile2 is the location of the encrypted file.
OutputFile2 is the location where to save the decrypted file.

### Overloads of all functions
Overloads of the constructor:
```cs
Encryption(SymmetricAlgorithm algorithm)
Encryption(SymmetricAlgorithm algorithm, byte[] key)
Encryption(SymmetricAlgorithm algorithm, string password, string salt, int iterations = 10000)
Encryption(SymmetricAlgorithm algorithm, int keySize, string password, string salt, int iterations = 10000)
```
Overloads of the CreateKey method(NOTE, THIS METHOD IS STATIC):
```cs
static byte[] CreateKey(int keySize, string password, string salt, int iterations = 10000)
static byte[] CreateKey(SymmetricAlgorithm algorithm, string password, string salt, int iterations = 10000)
```
Overloads of the Encryption functions:
```cs
string Encrypt(string text)
string Encrypt(string text, Encoding encoder)
byte[] Encrypt(byte[] data)

string Decrypt(string text)
string Decrypt(string text, Encoding encoder)
byte[] Decrypt(byte[] data)

byte[] GetKey()
```
Overloads of the FileEncryption functions:
```cs
Encrypt(string inputFile, string outputFile, int bufferSize = 1048576)
Decrypt(string inputFile, string outputFile, int bufferSize = 1048576)

byte[] GetKey()
```