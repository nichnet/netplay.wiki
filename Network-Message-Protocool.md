# Network Message Protocl

The Netplay library implements a custom binary protocol optimized for real-time communication between clients and servers. Each message follows a fixed, easy-to-parse binary format designed for efficient network transmission.

## Message Layout

Every message consists of four parts transmitted in this exact order:

1. **Length (2 bytes)** - Total size of the message **excluding** these 2 bytes themselves
2. **Options (1 byte)** - Bit flags for message options (compression, encryption, etc.)
3. **Type (2 bytes)** - Message type identifier
4. **Payload (variable length)** - The actual message data

```
[               Complete Message              ]
( Length ) ( Options ) (  Type  ) [  Payload  ]
( uint16 ) (  uint8  ) ( uint16 ) [    ...    ]
(   2b   ) (   1b    ) (   2b   ) [    ...    ]
```

### Message Structure Details

| Field | Size | Type | Description |
|-------|------|------|-------------|
| Length | 2 bytes | uint16 | Size of Options (1b) + Type (2b) + Payload length |
| Options | 1 byte | uint8 | Bit flags for message options |
| Type | 2 bytes | uint16 | Message type identifier (0-65535) |
| Payload | Variable | bytes | Serialized message data |

## Options Flags

The options byte uses individual bits to indicate message properties:

| Flag | Bit Position | Description |
|------|--------------|-------------|
| Compressed | 0 | Message payload is GZIP compressed |
| Encrypted | 1 | Message payload is encrypted |
| Reserved | 2-7 | Reserved for future use |

## Data Serialization

The payload contains serialized data using the following format for each data type:

### Primitive Types

| Type | Size | Format |
|------|------|--------|
| `byte` | 1 byte | Raw byte value |
| `boolean` | 1 byte | 0x00 (false) or 0x01 (true) |
| `short` | 2 bytes | Big-endian signed 16-bit integer |
| `int` | 4 bytes | Big-endian signed 32-bit integer |
| `long` | 8 bytes | Big-endian signed 64-bit integer |
| `float` | 4 bytes | Big-endian IEEE 754 single precision |

### Strings

Strings are encoded as UTF-8 with a length prefix:

```
[ Length ] [    UTF-8 Data    ]
[ uint16 ] [ variable length  ]
[   2b   ] [       ...        ]
```

- **Length**: Number of **bytes** (not characters) in the UTF-8 encoding
- **Data**: UTF-8 encoded string bytes

### Arrays

Arrays are serialized with a length prefix followed by elements:

```
[ Length ] [  Element 0  ] [  Element 1  ] [ ... ]
[ uint16 ] [     ...     ] [     ...     ] [ ... ]
[   2b   ] [     ...     ] [     ...     ] [ ... ]
```

- **Length**: Number of elements in the array
- **Elements**: Each element serialized according to its type

### Nested Objects

Nested `NetworkSerializable` objects are serialized recursively:

```
[ Has Object ] [ Object Length  ] [  Object Data  ]
[  boolean   ] [     uint16     ] [      ...      ]
[    1b      ] [       2b       ] [      ...      ]
```

## Protocol Properties

- **Byte Order**: Big-endian (network byte order)
- **Maximum Message Size**: 65,535 bytes (uint16 limit)
- **Default Buffer Size**: 1,024 bytes
- **Compression**: Optional GZIP compression for payloads
- **String Encoding**: UTF-8

## Message Examples

### Simple Chat Message

```java
@NetworkMessageHandler(value = 2, compressed = true)
public class NetworkMessageChat extends NetworkSerializable {
    @NetworkSerializableProperty(0)
    public String getSender() { return sender; }
    
    @NetworkSerializableProperty(1) 
    public String getMessage() { return message; }
}
```

For a chat message from "John" saying "Hello!":

```
Wire Format:
[  Length  ] [Options] [ Type ] [     Payload     ]
[ 0x00 0x11] [ 0x01  ] [0x00 0x02] [compressed data]
```

**Uncompressed payload breakdown:**
```
Sender length:  0x00 0x04  (4 bytes)
Sender data:    0x4A 0x6F 0x68 0x6E  ("John")
Message length: 0x00 0x06  (6 bytes) 
Message data:   0x48 0x65 0x6C 0x6C 0x6F 0x21  ("Hello!")
```

### Login Message

```java
@NetworkMessageHandler(0)
public class NetworkMessageLogin extends NetworkSerializable {
    @NetworkSerializableProperty(0)
    public String getUsername() { return username; }
}
```

For username "Alice":

```
Wire Format:
[  Length  ] [Options] [ Type ] [    Payload    ]
[ 0x00 0x09] [ 0x00  ] [0x00 0x00] [uncompressed]

Payload breakdown:
Username length: 0x00 0x05  (5 bytes)
Username data:   0x41 0x6C 0x69 0x63 0x65  ("Alice")
```

## Implementation Notes

1. **Property Order**: Serialization follows the order specified by `@NetworkSerializableProperty` annotations
2. **Compression**: Applied automatically when `@NetworkMessageHandler(compressed = true)` is set
3. **Type Safety**: Message types are validated during registry initialization
4. **Error Handling**: Invalid messages or unknown types throw exceptions during deserialization

## Compression Guidelines

Based on the compression overhead, compression is most effective for:

- **0-50 bytes**: Compression increases size by ~20% - avoid compression
- **50-80 bytes**: Compression is roughly size-neutral - optional
- **80+ bytes**: Compression reduces size by 20-60% - recommended
- **500+ bytes**: Compression reduces size by 50-80% - highly recommended

The library automatically handles compression/decompression when the `compressed` flag is set in the message handler annotation.