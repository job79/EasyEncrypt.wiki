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
            string FolderIn = Console.ReadLine();
            string FolderOut = Console.ReadLine();
            string Password = Console.ReadLine();
            string Salt = Console.ReadLine();

            /* Encryption
             * Encrypt a folder with HenkEncrypt
             * NOTE, HENKENCRYPT CREATES A ZIP FILE AND ENCRYPT THAT FILE.
             * BUT BECAUSE THE ZIP FILE ISN'T SECURE DELETED THIS SHOULD NOT BE USED TO ENCRYPT FILES ON THE SAME DISK.
             * IT'S OK IF YOU MOVE THE ENCRYPTED FOLDER TO A USB.
             * BUT DON'T USE IT FOR ANY OTHER PURPOSES BECAUSE THE ZIP CAN BE RECOVERD.
             * Read this for more information: https://www.howtogeek.com/125521/htg-explains-why-deleted-files-can-be-recovered-and-how-you-can-prevent-it/
             * NOTE, HenkEncrypt isn't insecure, but can be used for wrong purposes.
            Encrypt(SymmetricAlgorithm Algorithm, string InputPath, string OutputPath, string Password, string Salt = "HenkEncryptSalt", int Iterations = 10000, int KeySize = 0, int BufferSize = 1048576)
            Encrypt(SymmetricAlgorithm Algorithm, string InputPath, string OutputPath, byte[] Key, int BufferSize = 1048576)
             */
            //Example:

            //https://github.com/GHenkje/HenkEncrypt/wiki/Create-a-key
            byte[] Key = Encryption.CreateKey(Aes.Create(), Password, Salt, 10000, 16);

            //Same can be done like this:
            FolderEncryption.Encrypt(Aes.Create(),FolderIn,FileOut,Password,Salt, 10000, 16);

            //Folder encryption can be used on every file size,
            //HenkEncrypt takes a small piece of a file and encrypt it.
            //The size of a piece can be set using the BufferSize.
            //The buffersize need to be the same at encryption/decryption.

            //InputPath is the path to the folder that need to be encrypted.
            //OutputPath is the file that will be created.

            //Encrypt folder.
            FolderEncryption.Encrypt(Aes.Create(), FolderIn, FileOut, Password, Salt);

            /* Decryption
             * Decrypt a folder with HenkEncrypt.
             * THERE WILL ALSO BE A ZIP CREATED WITH DECRYPTED DATA.
            Decrypt(SymmetricAlgorithm Algorithm, string InputPath, string OutputPath, string Password, string Salt = "HenkEncryptSalt", int Iterations = 10000, int KeySize = 0, int BufferSize = 1048576)
            Decrypt(SymmetricAlgorithm Algorithm, string InputPath, string OutputPath, byte[] Key, int BufferSize = 1048576)
             */
            //Example:

            //Decrypt folder.
            FolderEncryption.Decrypt(Aes.Create(), FileIn, FolderOut, Password, Salt);
        }
    }
}