#### Public Members
```cs
// Constructors
StringArray(params string[] strings, in ByteSegment segment)
StringArray(in ByteSegment segment)

// Properties
string this[index] { get; init; }
ByteMember Count { get; init; }

// Static
static int LengthRequirement(params string[] strings)
```
#### Exceptions
- `NullReference` - `segment` or `strings` was null, both must be provided to encode/decode.
- `SegmentOutOfRange` - `segment` must have exact required length, use `StringArray.GetRequiredLength` to get exact length.
- `StringArrayOutOfRange` - `strings` was longer than  255 elements.
- `StringOutOfRange` - a string was longer than 255 bytes.
- `BadString` - a string was null or empty, every string must have 1 or more characters for safety.
- `IndexOutOfRange` - `index` was out out of range.

#### Remarks
`StringArray` can be used to encode/decode an array of strings, `ByteString` is recomended to encode/decode when using a single string. `StringArray` exposes an indexer which can be used to access the individual strings once encoding/decoding has finished. When encoding the input string(s) can be white space only, but not empty or null. Decoding will throw a `BadString` if any string is null or empty, also note that an invalid segemnt used when decoding *might* not throw the error. The error is only thrown when a null or empty string is detected in the `Offset` segment.
#### Byte Format Pseudocode
```cs
byte[1] Count;
byte[Count] Offset;
byte[SumOfElements(Offset)] Body;
RequiredLength(string[] strings) => 1 + strings.Length + SumOfElements(strings);
```