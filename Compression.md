# C# Example
```csharp
string inputString = "".PadRight(1000, 'z');
Compression compression = new Compression();
byte[] inputBytes = Encoding.UTF8.GetBytes(inputString);
byte[] compressedBytes = compression.CompressBytes(inputBytes);
byte[] decompressedBytes = compression.DecompressBytes(compressedBytes);
string outputString = System.Text.Encoding.UTF8.GetString(decompressedBytes);
```