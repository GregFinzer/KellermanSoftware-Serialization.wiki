# C# Example
```csharp
string inputString = "".PadRight(1000, 'z');
Compression compression = new Compression();
byte[] inputBytes = Encoding.UTF8.GetBytes(inputString);
byte[] compressedBytes = compression.CompressBytes(inputBytes);
byte[] decompressedBytes = compression.DecompressBytes(compressedBytes);
string outputString = System.Text.Encoding.UTF8.GetString(decompressedBytes);
```

# VB.NET Example
```vbnet
Dim inputString As String = "".PadRight(1000, "z"c)
Dim compression As New Compression()
Dim inputBytes() As Byte = Encoding.UTF8.GetBytes(inputString)
Dim compressedBytes() As Byte = compression.CompressBytes(inputBytes)
Dim decompressedBytes() As Byte = compression.DecompressBytes(compressedBytes)
Dim outputString As String = System.Text.Encoding.UTF8.GetString(decompressedBytes)

```