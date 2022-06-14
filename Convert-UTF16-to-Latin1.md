**Problem**. We got a data file in XML, but it is encoded in UTF16. Cuis is bases on Latin1 characters, so, if possible we should convert to this character set before doing any operation. 

**Solution**. Provided by Juan on the mailing list on date 11-Jun-2022.
```
utf16 _ 'expo-test-IT-UTF16.xml' asFileEntry binaryContents.
possibleBOM _ utf16 copyFrom: 1 to: 2.
isLittleEndian _ true. "use your best guess"
possibleBOM = #[255 254] ifTrue: [
    isLittleEndian _ true.
    utf16 _ utf16 copyFrom: 3 to: utf16 size ].
possibleBOM = #[254 255] ifTrue: [
    isLittleEndian _ false.
    utf16 _ utf16 copyFrom: 3 to: utf16 size ].
String streamContents: [ :out |
    index _ 1.
    [index < utf16 size] whileTrue: [
        codePoint _ utf16 unsignedShortAt: index bigEndian: isLittleEndian not.
        out nextPut: (Character codePoint: codePoint).
        index _ index + 2 ]].
```