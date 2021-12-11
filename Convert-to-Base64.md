### Problem

Encode a String to Base64.

### Solution

Convert to ByteArray and then encode using #base64Encoded:

```Smalltalk

'Hello World' asByteArray base64Encoded "=>  'SGVsbG8gV29ybGQ=' "
```