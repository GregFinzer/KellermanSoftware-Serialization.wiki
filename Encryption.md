# C# Example
```csharp
Encryption encryption = new Encryption();
             
string creditCardNumber = "4444333322221111";
byte[] inputBytes = Encoding.UTF8.GetBytes(creditCardNumber);
string password = "&%)(&JUI";
 
byte[] encrypted = encryption.EncryptBytes(inputBytes, password);
byte[] decrypted = encryption.DecryptBytes(encrypted, password);
string decryptedCreditCardNumber = System.Text.Encoding.UTF8.GetString(decrypted);
'''