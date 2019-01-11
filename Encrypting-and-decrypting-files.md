```cs
using System;
using System.Security.Cryptography;
using HenkEncrypt;

namespace HenkEncryptExample
{
    class Program
    {
        static void Main(string[] args)
        {
            string FileIn = Console.ReadLine();
            string FileOut = Console.ReadLine();
            string Password = Console.ReadLine();
            string Salt = Console.ReadLine();

            /* Encryption
             * Encrypt a file with HenkEncrypt
            Encrypt(SymmetricAlgorithm Algorithm, string InputPath, string OutputPath, string Password, string Salt = "HenkEncryptSalt", int Iterations = 10000, int KeySize = 0, int BufferSize = 1048576)
            Encrypt(SymmetricAlgorithm Algorithm, string InputPath, string OutputPath, byte[] Key, int BufferSize = 1048576)
             */
            //Example:

            //https://github.com/GHenkje/HenkEncrypt/wiki/Create-a-key
            byte[] Key = Encryption.CreateKey(Aes.Create(), Password, Salt, 10000, 16);

            //Same can be done like this:
            FileEncryption.Encrypt(Aes.Create(),FileIn,FileOut,Password,Salt, 10000, 16);

            //File encryption can be used on every file size,
            //HenkEncrypt takes a small piece of a file and encrypt it.
            //The size of a piece can be set using the BufferSize.
            //The buffersize need to be the same at encryption/decryption.

            //InputPath is the path to the file that need to be encrypted.
            //OutputPath is the file that will be created.

            //Encrypt file.
            FileEncryption.Encrypt(Aes.Create(), FileIn, FileOut, Password, Salt);

            /* Decryption
             * Decrypt a file with HenkEncrypt.
            Decrypt(SymmetricAlgorithm Algorithm, string InputPath, string OutputPath, string Password, string Salt = "HenkEncryptSalt", int Iterations = 10000, int KeySize = 0, int BufferSize = 1048576)
            Decrypt(SymmetricAlgorithm Algorithm, string InputPath, string OutputPath, byte[] Key, int BufferSize = 1048576)
             */
             //Example:

            //Decrypt file.
            FileEncryption.Decrypt(Aes.Create(), FileOut, FileIn, Password, Salt);

            //!~NOTE, FILES ARE NOT COMPLETE GONE WITH FILE.DELETE(). YOU SHOULD NOT DO THAT.~!
            //!~Read this for more information: https://www.howtogeek.com/125521/htg-explains-why-deleted-files-can-be-recovered-and-how-you-can-prevent-it/ ~!
        }
    }
}
