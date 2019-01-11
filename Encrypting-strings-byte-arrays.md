```cs
using System;
using System.Security.Cryptography;
using System.Text;
using HenkEncrypt;

namespace HenkEncryptExample
{
    class Program
    {
        static void Main(string[] args)
        {
            string PlainText = Console.ReadLine();
            string Password = Console.ReadLine();
            string Salt = Console.ReadLine();

            /* Encryption
             * Encrypt a string/byte[] with HenkEncrypt
            string Encrypt(SymmetricAlgorithm Algorithm, string Text, string Password, string Salt = "HenkEncryptSalt", int Iterations = 10000, int KeySize = 0)
            string Encrypt(SymmetricAlgorithm Algorithm, string Text, byte[] Key)
            byte[] Encrypt(SymmetricAlgorithm Algorithm, byte[] Data, string Password, string Salt = "HenkEncryptSalt", int Iterations = 10000, int KeySize = 0)
            byte[] Encrypt(SymmetricAlgorithm Algorithm, byte[] Data, byte[] Key)
             */
             //Example:

            //https://github.com/GHenkje/HenkEncrypt/wiki/Create-a-key
            byte[] Key = Encryption.CreateKey(Aes.Create(), Password, Salt, 10000, 16);

            //Same can be done like this:
            Encryption.Encrypt(Aes.Create(), "Plain text", Password, Salt, 10000, 16);

            //This lines will do the same.
            //It will give different outputs, because HenkEncrypt use a random iv.
            //A random iv will protect your output from being compared with another output.
            //Here we will encrypt a string.
            Console.WriteLine(Encryption.Encrypt(Aes.Create(), PlainText, Key));//Encrypt with a advanced key.       
            Console.WriteLine(Encryption.Encrypt(Aes.Create(), PlainText, Password, Salt));//Encrypt string and create key.

            Console.WriteLine(Convert.ToBase64String(Encryption.Encrypt(Aes.Create(), Encoding.UTF8.GetBytes(PlainText), Key)));//Encrypt byte[] with key.
            Console.WriteLine(Convert.ToBase64String(Encryption.Encrypt(Aes.Create(), Encoding.UTF8.GetBytes(PlainText), Password, Salt)));//Encrypt byte[] and create key.
            //Other alghoritms can be used like this:
            Console.WriteLine(Encryption.Encrypt(TripleDES.Create(), PlainText, Password, Salt));//Encrypt string using TripleDES   

            /* Decryption
             * Decrypt a string/byte[] with HenkEncrypt
            string Decrypt(SymmetricAlgorithm Algorithm, string Text, string Password, string Salt = "HenkEncryptSalt", int Iterations = 10000, int KeySize = 0)
            string Decrypt(SymmetricAlgorithm Algorithm, string Text, byte[] Key)
            byte[] Decrypt(SymmetricAlgorithm Algorithm, byte[] Data, string Password, string Salt = "HenkEncryptSalt", int Iterations = 10000, int KeySize = 0)
            byte[] Decrypt(SymmetricAlgorithm Algorithm, byte[] Data, byte[] Key)
             */
             //Example:

            //First we will encrypt a string.
            string EncryptedString = Encryption.Encrypt(Aes.Create(), PlainText, Password, Salt);

            //Now we will decrypt string,
            //NOTE, the key need to be the same.
            //If we create a new key the Password, Salt, Iterations and KeySize need to be the same.
            //HenkEncrypt will throw an error if it can't decrypt the input.
            Console.WriteLine(Encryption.Decrypt(Aes.Create(), EncryptedString, Password, Salt));

            //Example with DES.
            EncryptedString = Encryption.Encrypt(DES.Create(), EncryptedString, Password, Salt);
            Console.WriteLine(Encryption.Decrypt(DES.Create(), EncryptedString, Password, Salt));

            //Example with TripleDES.
            EncryptedString = Encryption.Encrypt(TripleDES.Create(), PlainText, Password, Salt);
            Console.WriteLine(Encryption.Decrypt(TripleDES.Create(), EncryptedString, Password, Salt));
        }
    }
}