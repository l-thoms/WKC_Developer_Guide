<p style="text-align: center;">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./res/0.3.0_dark.svg">
    <img src="./res/0.3.0.svg" alt="WKC Logo" width="300">
  </picture>
</p>

[简体中文](./README_CN.md)

# WKC Developer Guide

This document specifies protocol version **v0.3.0.0**, the application layer that connects a controller, typically a phone, to a Kigurumi mask terminal. It is intended to be self-contained: any platform, language or Bluetooth stack that conforms to the rules below can interoperate with any other conforming implementation.

## 1. Overview

The protocol provides the controller with four capabilities:

* transmitting key codes that operate the mask interface;
* reading and modifying the shortcut table, which holds the quick actions of the mask;
* reading and modifying the settings table, which holds device information and configuration;
* displaying a short message on the mask, referred to as *chat*.

The protocol does not use BLE pairing or bonding. Authentication is performed at the application layer, by a handshake based on RSA-2048 with OAEP-SHA256 in which the user confirms a passkey shown on the mask. The same handshake delivers the AES-256-GCM session key that protects all subsequent frames. Placing authentication at the application layer gives the phone side uniform behaviour across platforms.

Above these mechanisms stands a single requirement: the information the mask receives must not be alterable by any party within radio range. The kiger cannot observe who is transmitting, so the mask must verify it.

The mask must be capable of OSD display and must support BLE 5.0 extended advertising. All other hardware characteristics are determined by the device.

## 2. Versioning

Every implementation carries a four-byte version: major, minor, patch and build. Version v0.3.0.0 is `00 03 00 00`.

The device reports its version in every advertisement (§4); the controller declares the version it is about to use inside the authentication message (§6.3). Both consist of the same four bytes in the same order.

Feature detection is based on the minor byte. A controller written to this document may expect the service, characteristics and messages described here from any device whose minor byte is 3 or higher. A lower minor byte indicates an earlier layout of the protocol, which lies outside the scope of this document.

Support for earlier revisions is optional. A device that does not support them advertises a minimal supported version (§4.1, block `0x05`). The controller should examine that value before connecting: if its own version is lower than the minimum, the connection cannot succeed and should not be attempted. If the block is absent, both parties communicate using the lower of the two versions; this is the value the controller declares in the authentication message.

## 3. GATT Service

The entire protocol is carried by a single primary service.

| Role | UUID | Operations | Purpose |
|------|------|------------|---------|
| Service | `d80a299e-97fe-4d47-b85d-f7cb232f57d7` | — | WKC protocol |
| Security | `3aef5b0f-1638-471f-97f9-a898e94e8855` | Read, Write, Notify | Public key and authentication |
| Command | `0913290d-e7ba-4830-8252-b839386261d9` | Read, Write, Indicate | Commands and their output |
| Chat | `2b3ffd95-6555-4538-b2a1-515bf682b0ba` | Read, Write, Notify | Messages from a phone without full access |

The following properties apply:

* The security characteristic is always readable and writable, since pairing must be possible before any authorisation exists.
* The command characteristic responds only after the connection has authenticated. Until then, access is refused with the ATT errors `Read Not Permitted` and `Write Not Permitted`.
* The command characteristic uses indications rather than notifications. An indication is acknowledged by the client, so the response to a write may arrive after the write call has returned.
* The chat characteristic does not require prior authentication; each frame carries its own proof (§12).

With the exception of the RSA public key itself, all content written to and read from these characteristics is protected by the session encryption of §6.7.

## 4. Device Discovery

The device advertises as a connectable peripheral. A WKC device is identified by the service UUID above, advertised either as Service Data with a 128-bit UUID or in the list of 128-bit service UUIDs. Both forms carry the UUID in Bluetooth wire order, that is, little endian.

The advertisement also carries the device name, the LE role (peripheral) and the manufacturer data described below. The advertising interval, the transmit power and whether advertising continues while connected are determined by the firmware; the only requirement is that a passive scanner can observe the device.

### 4.1 Manufacturer data

```
+---------+---------+--------+--------+--------+--------+-----------+
| head[0] | head[1] | ver[0] | ver[1] | ver[2] | ver[3] | TLV ...   |
+---------+---------+--------+--------+--------+--------+-----------+
  2 bytes                    4 bytes
```

The two header bytes have no fixed meaning and may be used to identify a vendor's product; the reference device transmits `1e 3b`. The four following bytes carry the version described in §2.

The remainder is a sequence of TLV blocks:

```
+-------------+-----------+-------------------+
| length (1B) | type (1B) | data (length-1 B) |
+-------------+-----------+-------------------+
```

`length` includes the type byte, hence `length = 1 + len(data)`. A block with `length == 1` carries no data and indicates that the field is empty. A zero length byte marks the end of the block list; the remaining bytes are padding and are ignored.

| Type | Field | Format |
|------|-------|--------|
| `0x00` | Owner | UTF-8 string |
| `0x01` | Character | UTF-8 string |
| `0x02` | Manufacturer | UTF-8 string |
| `0x03` | Model | UTF-8 string |
| `0x04` | Personal signature | UTF-8 string |
| `0x05` | Minimal supported version | 4 bytes, same layout as the version field |
| `0x06` | Background colour | 3 bytes: R, G, B |
| `0x07` | Background image URL | UTF-8 string |
| `0x08` | Chat status | 1 byte: `0` disabled, `1` limited, `2` open |
| `0xff` | Manufacturer specific | Free form |

An empty string is transmitted as a block with `length == 1`, which informs the controller that the field has been cleared; any cached value should then be discarded. A field absent from the advertisement has not been modified, and its cached value may be retained.

### 4.2 Splitting the data across advertising sets

A single advertising set rarely accommodates a fully populated manufacturer data block, so a device may distribute it across several sets or several Manufacturer Specific Data fields. Both arrangements are read in the same manner:

* the first block of the connectable advertising set carries full six header bytes, that is, the header and the version;
* each subsequent block repeats only the two header bytes, and the remainder continues the TLV stream from where the previous block ended;
* a block carries at most 126 bytes of payload, so a TLV may be divided between two blocks.

Consequently, the controller concatenates the payloads of all Manufacturer Specific Data fields of the device in the order received, removes six bytes from the first and two from each of the others, and parses the result as a single continuous TLV stream. Parsing block by block is not valid.

The reference device uses two advertising sets: a connectable one carrying the first section, from owner to chat status, and a non-connectable one carrying the remainder, namely the personal signature and the background image URL. Both start and stop together.

## 5. Connecting

1. Connect to the device address.
2. If the platform permits, request an MTU of 240 or greater.
3. Discover the service and its characteristics.

The MTU request is a convenience rather than a requirement. At 240, one chunk of table output (§9) or a single indication fits within one ATT packet, which reduces the number of round trips; smaller values remain functional.

Two messages exceed a single ATT write payload: the authentication message, a fixed 256-byte RSA ciphertext, and every chat frame. Below an MTU of 259 they no longer fit within one write and must use the prepared write procedure. A device must support this procedure, and the controller should use write-with-response for both.

## 6. Pairing and Security

Pairing deliberately avoids BLE bonding, so that the experience is uniform on every phone. The handshake that authenticates the controller also delivers the key for the command channel.

The provisions of this chapter serve one objective: the safety of the kiger. A command is executed only when it originates from the holder of a key, and a frame modified in transit fails its authentication tag before it can take effect.

### 6.1 Keys

The device generates an RSA-2048 key pair at start-up and exports the public key on the security characteristic. The private key never leaves the device. The scheme is RSA-OAEP with SHA-256, using MGF1-SHA256 and an empty label.

The public key is a DER-encoded PKCS#1 `RSAPublicKey`, the form exported by PSA Crypto and accepted by .NET `ImportRSAPublicKey`. It measures approximately 270 bytes, which exceeds one ATT read payload, so the controller must use a long read.

The controller also generates a fresh 32-byte AES-256 key for each handshake and delivers it within the encrypted message. That key protects the command channel thereafter.

### 6.2 Passkey

Each connection is assigned a new six-digit passkey in the range 000000 to 999999, generated by the device and displayed on its own screen. The user reads it and enters it into the phone.

### 6.3 First pairing

```
0x00  SHA256(SHA256(pub) || SHA256(passkey))  trust key  AES key  timestamp  version
 1B                  32B                          16B       32B       8B        4B
```

93 bytes in total.

* `0x00` denotes a first pairing.
* `hash` is `SHA256(SHA256(public key) || SHA256(passkey))`, the passkey being encoded as a 32-bit little-endian integer.
* The trust key consists of 16 random bytes chosen by the controller and becomes the key stored by the phone for this device.
* The AES key is the 32-byte session key.
* The timestamp is the controller's time in microseconds since 1970-01-01, encoded as a little-endian `uint64`.
* The version consists of the four bytes defined in §2.

The message is encrypted with RSA-OAEP-SHA256 and written to the security characteristic. The device decrypts it and recomputes the hash. On a match it stores the trust key, imports the AES key and responds with success (§6.5); otherwise it responds with failure.

The timestamp additionally sets the device clock, which is why no separate time synchronisation step exists.

### 6.4 Re-authentication

A device that has been paired holds a trust key, so the passkey is not required again. The message is shorter: the trust key itself is not transmitted, only its hash.

```
0x01  SHA256(SHA256(pub) || SHA256(trust))  AES key  timestamp  version
 1B                 32B                       32B       8B        4B
```

73 bytes in total, with the same field rules. The device recomputes the hash for each trust key it has stored and accepts the message when one matches.

### 6.5 Authentication result

Success is answered with one encrypted frame (§6.7) whose plaintext is:

```
0x00  SHA256(SHA256(AES key) || SHA256(trust key))
 1B                  32B
```

This allows the controller to confirm that the device holds the same two keys, rather than assuming that the write succeeded.

Failure is not a frame. It consists of a single plain byte:

| Value | Meaning |
|-------|---------|
| `0x01` | Failed — passkey or key mismatch, malformed message, unsupported version |
| `0x02` | Occupied — another connection is already authorised |

The controller should treat an undecryptable response and a single-byte response as failure. Only one connection may hold full access at any time; a second attempt is refused with `0x02` and the link is terminated. A connection already serving as a chat session cannot authenticate for full access either; a new connection is required.

### 6.6 Trust keys

The number of trust keys retained by a device is determined by the firmware. More recent keys take precedence, the oldest are discarded first, and the list persists across reboots. After successful authentication the connection is the authorised one and the command characteristic becomes usable. On disconnection the authorisation and the session key are discarded, and the device returns to advertising.

### 6.7 Session encryption

Every frame on the command characteristic is wrapped as follows, including commands, responses, command output and notifications. `||` denotes concatenation.

```
+----------+---------------------------+-----------+
| IV       | ciphertext                | tag       |
| 12 bytes | same length as plaintext  | 16 bytes  |
+----------+---------------------------+-----------+
plaintext = payload || timestamp
```

* AES-256-GCM without additional authenticated data.
* The IV is random per frame and is prepended to the frame.
* The timestamp is an 8-byte little-endian integer in microseconds since 1970-01-01.

The timestamp prevents replay: the receiver retains the highest value it has accepted and discards any frame that is not strictly newer. A frame occupies `len(payload) + 36` bytes.

These counters are valid for the lifetime of the key pair to which they belong. For as long as a device serves the same public key, they must not be reset, neither on disconnection nor on restart, and a timestamp lower than the highest accepted value is rejected even if it arrives days later. Generating a new key pair is the only circumstance that justifies a reset: the authentication timestamp may then restart from zero, because messages encrypted for the old key cannot be replayed against the new one. A controller whose clock has fallen behind the last accepted value must await a key rotation by the device.

## 7. Command Protocol

After authentication the controller writes commands to the command characteristic, one frame each (§6.7).

### 7.1 Command frame

```
+----------+------------------+
| command  | payload (0..N)   |
+----------+------------------+
```

### 7.2 Commands

| Value | Name | Payload |
|-------|------|---------|
| `0x00` | NONE | — |
| `0x01` | KEY_CODE | one key code (§10) |
| `0x02` | TIME_SYNC | *deprecated* |
| `0x03` | READ_SHORTCUT_TABLE | optional group name |
| `0x04` | READ_SHORTCUT_ITEM | item `name` |
| `0x05` | WRITE_SHORTCUT | JSON object (§8.4) |
| `0x06` | READ_SETTINGS_TABLE | optional group name |
| `0x07` | READ_SETTINGS_ITEM | item `name` |
| `0x08` | WRITE_SETTINGS | JSON object (§8.4) |

### 7.3 Immediate result

Every command is answered with exactly one frame containing a single status byte. For read commands that byte indicates only whether a payload has been prepared; the payload itself is retrieved by a separate read (§9). The status is encrypted in the same manner as any other frame.

### 7.4 Command details

**KEY_CODE** transmits one key code to the mask interface.

**TIME_SYNC** is deprecated. The clock is set by the timestamp of the authentication message, so there is no need to transmit it.

**READ_SHORTCUT_TABLE** prepares the complete shortcut table, or a single group when a UTF-8 group name follows the command byte. An unknown name is answered with `0x01`.

**READ_SHORTCUT_ITEM** prepares the value of one item, identified by its UTF-8 name.

**WRITE_SHORTCUT** applies one or more shortcut values.

**READ_SETTINGS_TABLE** prepares the complete settings table, or a single group when a name follows.

**READ_SETTINGS_ITEM** prepares one settings value.

**WRITE_SETTINGS** applies one or more settings values.

### 7.5 Result values

| Value | Meaning |
|-------|---------|
| `0x00` | Success; for a read command, the payload is ready |
| `0x01` | Failure — unknown item or group, malformed JSON, unsupported command |

`0x02` is an authentication result only and does not appear here.

A write may carry several keys, but the command must still fit within one write; otherwise it is divided into several.

## 8. Tables and JSON

Shortcut and settings data are exchanged as JSON documents. A table is an array of groups, a group has a `name`, a `display_name` and `items`, and an item has a `name`, a `display_name`, a `type` and a value.

The set of items is determined by the firmware. This document defines the structure and the value encoding, not the item list; the examples below correspond to the reference device.

### 8.1 Item types

| `type` | Meaning |
|--------|---------|
| `action` | a button; `options` holds the labels of its actions |
| `switch` | boolean |
| `integer` | integer within `[min, max]` |
| `decimal` | real number within `[min, max]` |
| `picker` | one of `options`; `value` is the index |
| `string` | UTF-8 text of at most `length` bytes |

### 8.2 Full table

```json
[
  {
    "name": "shortcuts",
    "display_name": "Shortcuts",
    "items": [
      { "name": "camera", "display_name": "Camera", "type": "action", "options": ["Open"] },
      { "name": "eye",    "display_name": "Eye",    "type": "integer", "min": 0, "max": 3, "value": 1 },
      { "name": "lock",   "display_name": "Lock",   "type": "picker", "options": ["Unlock", "Lock"], "value": 0 }
    ]
  },
  {
    "name": "device_info",
    "display_name": "Device info",
    "items": [
      { "name": "device_name", "display_name": "Device name", "type": "string", "length": 30, "value": "WKC Lite" },
      { "name": "owner",       "display_name": "Owner",       "type": "string", "length": 30, "value": "" }
    ]
  }
]
```

| Field | Type | Present for | Meaning |
|-------|------|-------------|---------|
| `name` | string | everything | machine identifier, used in writes and item reads |
| `display_name` | string | table output | label shown to the user |
| `type` | string | table output | see §8.1 |
| `options` | string[] | `action`, `picker` | the available choices |
| `min`, `max` | number | `integer`, `decimal` | bounds |
| `value` | by type | all but `action` | current value |
| `length` | number | `string` | maximum byte length |

An `action` carries no value when it is read. It represents a button, and the labels in `options` are sufficient for the controller to render it. The value appears only in the reverse direction, when the controller writes the index of the option that was selected (§8.4).

### 8.3 Single item

Reading a single item returns its name and its value. An `action` has no value and returns its option labels instead:

```json
{ "name": "eye", "value": 2 }
{ "name": "camera", "options": ["Open"] }
```

`display_name` is not repeated, so a controller displaying a single value should obtain the label from the table it has already loaded.

### 8.4 Writes

A write is an object mapping item names to new values:

```json
{ "eye": 2 }
{ "device_name": "WKC Lite" }
{ "capture_with_osd": true }
{ "output_mode": 1 }
{ "camera": 0 }
```

Several keys may be combined. The encoding follows the item type: boolean for `switch`, number for `integer`, `decimal` and `picker` (the index), string for `string`, and for `action` the index of the selected option, which is the only circumstance in which an action carries a value. A write containing an unknown name applies the entries it can and is answered with `0x01`.

## 9. Reading Command Output

Certain platforms cannot perform long reads reliably, so command output is divided into chunks. After a read command, the command characteristic is read repeatedly until the final chunk arrives.

Each chunk decrypts to:

```
+--------+------------------+
| flag   | payload (N bytes)|
+--------+------------------+
```

`flag == 0x00` marks the final chunk and `0x01` indicates that another read follows. The payloads are concatenated, omitting each flag byte, to obtain the UTF-8 JSON document. Each chunk is an independent frame and therefore carries its own timestamp.

The device divides the output so that one chunk fits within one read response. The reference device uses 200 bytes of payload, which is the capacity left by an MTU of 240 after the flag, the timestamp and the GCM overhead are deducted. A controller that requires only a single value may read one item or one group instead of the complete document.

## 10. Key Codes

The payload of KEY_CODE is one byte:

| Code | Key |
|------|-----|
| `0x01` | Up |
| `0x02` | Left |
| `0x03` | Right |
| `0x04` | Down |
| `0x05` | OK / Enter |
| `0x06` | Menu |
| `0x07` | Back |

## 11. Notifications

When a value that the controller may be displaying changes on the device, whether because a control on the mask was operated or because the value was written through another path, the device indicates the change on the command characteristic. Two forms exist.

### 11.1 One item changed

```
0x10  category  item name (UTF-8)
```

The controller reads that item again (§8.3) and refreshes its display.

### 11.2 A group or a table changed

```
0x11  category  group name (UTF-8)
```

An empty group name indicates that the entire table has changed and should be reloaded.

`category` is `0` for the shortcut table and `1` for the settings table. Both notifications are encrypted in the same manner as any other frame, and `0x10` and `0x11` are distinct from the command results of §7.5.

A notification is an indication rather than a synchronisation mechanism. A controller may miss one while disconnected, and should therefore refresh its display when it connects.

## 12. Chat

Chat allows a phone that does not hold full access to display a short message on the mask. Its primary purpose is remote communication between the support crew or one kiger and the another kiger: a cue, a reminder or a word of encouragement, without assuming control of the mask. It is a separate channel with its own key, so the mask need not relinquish control access in order to display a message.

### 12.1 Availability

The device announces its chat status in the advertisement (block `0x08`) and, where it exposes one, in its settings.

| Status | Meaning |
|--------|---------|
| `0` Disabled | chat is off; every frame is rejected |
| `1` Limited | only a sender that proves a key is accepted |
| `2` Open | a plain message is accepted from anyone |

With status `2` no key is required, which also means that the sender is not verified. A controller holding full access should nevertheless use the limited path in this situation, so that the message is authenticated and treated by the device in the same manner as any other chat message.

### 12.2 Channel and keys

The chat characteristic is accessible without authentication. Reading it returns the RSA public key, silently: no passkey is generated, since this is not a control session. Writing it accepts exactly one RSA-encrypted frame, and the response is delivered as a notification on the same characteristic.

Each frame begins with a type byte and ends with the controller's version and timestamp; the entire frame is encrypted as a single RSA-OAEP-SHA256 block. RSA-2048 leaves 190 bytes of plaintext, which bounds the size of a frame.

Chat maintains its own timestamp, independent of the command channel: the device retains the last accepted value and rejects any frame that is not newer.

### 12.3 Open access

```
0x00  message (UTF-8)  version  timestamp
```

`1 + message + 12` bytes, so a message may be up to 177 bytes.

Once the message has been displayed, the device answers with a plain `0x00`. The mask labels the message with the GAP name of the phone, read from characteristic `0x2A00`; a phone that requires a readable label should set one.

### 12.4 Applying for a chat key

A chat key is a 16-byte secret that allows a phone to reach a device in limited mode without holding control access. It is requested once per phone:

```
0x01  SHA256(SHA256(pub) || SHA256(chat code))  chat key  version  timestamp
```

`1 + 32 + 16 + 12` bytes, 61 in total.

The chat code is a six-digit code generated by the device. It differs from the pairing passkey and is not time-critical. The manner in which the device communicates it to the user is determined by the firmware: it may be displayed on the mask, or offered in the settings table to a controller that already holds access.

The device stores the key, answers `0x00` and closes the link. The request must originate from a connection that is neither the authorised connection nor already registered for chat, and it can be made only once per connection; a new key requires a new connection.

### 12.5 Limited access

A message in limited mode requires two frames. The first proves that the sender holds a key and proposes a session key:

```
0x02  SHA256(SHA256(pub) || SHA256(key))  AES key (32)  version  timestamp
```

`1 + 32 + 32 + 12` bytes, 77 in total.

The device accepts either the chat key or a full-access trust key and answers with an encrypted frame whose plaintext is:

```
0x00  SHA256(SHA256(AES key) || SHA256(key))
```

On the wire that response occupies 61 bytes — the IV, 33 bytes of ciphertext and a tag — which allows the controller to verify that the device derived the same session key.

The message follows:

```
0x03  IV (12)  AES-GCM(message)  tag (16)  version  timestamp
```

`1 + 12 + message + 16 + 12` bytes, so a message may be up to 149 bytes. The answer is a plain `0x00`.

A controller already connected with full access omits the first frame: the session key of §6.7 is the key the device holds for that connection, so `0x03` may be sent directly.

### 12.6 Answers and lifecycle

A rejected frame is answered with a plain `0x01` and the link is terminated. `0x00` indicates that the message has been displayed.

The device closes the link after answering a chat message, so for a chat-only sender one message corresponds to one connection. A full-access connection remains established and is terminated only when the device rejects a frame.

## 13. Reference Implementations

Both reference implementations are open source and conform to this document; neither is mandatory.

* **Device** — WKCLite on an ESP32-S3 with ESP-IDF, using NimBLE for GATT and extended advertising and PSA Crypto for RSA and AES. The protocol resides in `main/protocol/`.
* **Controller** — WkcCommunicator, a .NET MAUI application for Android using `Plugin.BLE` and `System.Security.Cryptography`. The protocol code resides in `Utils/`.

Neither choice affects interoperability. A device must advertise the service, implement the messages above and keep its private key confidential; a controller must implement the corresponding side of the same exchange.

---

<p style="text-align: center;">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./res/WKC_dark.svg">
    <img src="./res/WKC.svg" alt="WKC Logo" width="300">
  </picture>
</p>
