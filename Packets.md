### Packets structure

- **Header** 12 bytes size.
The header contains the following data:
  - **short** _flag_. If its value is **-1** the client will immediately close the connection with the server. This must be used in the last packet sent to the client before close the connection (on logout).
  - **int** _sender_id_. On Client-Server packets it must be the player's id. On Peer-to-peer packets it may contain other player's id if sent by the match's host.
  - **int** _target_id_. The id of the target player. Used only for Peer-to-peer packets. Required by the server to make match packets broadcasting to work.
  - **short** _body_size_. The size of the packet's body.
- **Body** Its size is specified in the header.
  - The first 4 bytes represents the message id.

### Packets cryptography

**Server packets** are not encrypted.
***
**Client packets** use a simple encryption which XORs each byte by the encryption key (default is 229, but this may be changed easily). However the packet header is not encrypted.

Pseudo code for the encryption/decryption algorithm, assuming the data does not contain the header:

```
FOR i = 0 TO body_length
    decrypted[i] = encrypted[i] XOR 229
ENDFOR
```

This is the java code from the emulator project:

``` java
private static final byte ENCRYPTION_KEY = (byte) 229;

public static ByteBuf decrypt(ByteBuf buffer, boolean header) {
    for (int i = 0; i < buffer.readableBytes(); i++) {
        // if there is a header we ignore the first 12 bytes (header size)
        if (!header || i >= 12) {
            buffer.setByte(i, buffer.getByte(i) ^ ENCRYPTION_KEY);
        }
    }
    return buffer;
}
```

Because this method used a XOR, it can be used for both encrypting and decrypting.

### Endianness

The byte order is **Little Endian**.

### List of packets

The list of packets analyzed can be found in [<root directory>/doc/packets/](https://github.com/neikeq/KicksEmu/tree/master/doc/packets)