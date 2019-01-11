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
            string PlainText = Console.ReadLine();
            string Password = Console.ReadLine();

            /* CreateKey
             * Create a key for a specific algorithm
             * If keysize is equal to 0 HenkEncrypt will automatically get the right KeySize.
            byte[] CreateKey(SymmetricAlgorithm Algorithm, string Password, string Salt = "HenkEncryptSalt", int Iterations = 10000, int KeySize = 0)
             */
             //Example:
            string Salt = "Salt,used to generate key";
            //Create a key for Aes(256 bits, 32 bytes).
            //Algorithm(Aes.Create()) will be used if you don't specific a key length, can be set to Null if not used.
            byte[] Key = Encryption.CreateKey(Aes.Create(), Password, Salt);
            //Create a key for TrippleDes
            byte[] TrippleDESKey = Encryption.CreateKey(TripleDES.Create(), Password, Salt);
            //Create a key for DES
            byte[] DESKey = Encryption.CreateKey(DES.Create(), Password, Salt);

            //Generate a key on the advanced way.
            //Algorithm(Aes.Create()) will be used if you don't specific a key length, can be set to Null if not used.
            //Salt is a random string, it will be converted to bytes and used as salt to generate the key.
            //10000 are the iterations that will be used to create the key(using pbkdf2).
            //16 is the keysize in bytes, 16 * 8 = 128 so we will have a 128 bits key.
            byte[] AdvancedKey = Encryption.CreateKey(Aes.Create(), Password, Salt, 10000, 16);
        }
    }
}