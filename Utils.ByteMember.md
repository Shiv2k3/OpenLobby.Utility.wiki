#### Public Members
```c#
// Constructors
ByteMember(in ByteSegment segment, in byte value)
ByteMember(in ByteSegment segment, in bool value)
ByteMember(in ByteSegment segment)

// Properties
byte Value { get; }
bool AsBool { get; }
```
#### Remarks
`ByteMember` can be used to encode/decode `value`  into `segment`, which  must have a count of 1, boolean values are only `false` when `value == 0`. Either `Value` or `AsBool` can be called once encoding/decoding is finished.
#### Exceptions
* `SegmentOutOfRange` - The provided `segment` was not the required length, `segment` must always have a count of 1.