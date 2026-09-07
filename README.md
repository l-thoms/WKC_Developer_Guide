[简体中文](./README_CN.md)

# WKC Developer Guide

This document is intended to guide the development of Kigurumi mask terminals and mobile control applications that comply with the WKC communication protocol requirements. The current protocol version is **v0.2.0.0**.

> [!WARNING]
> **Breaking change: not compatible with v0.1.x.** Protocol v0.2.0.0 is a backward-incompatible redesign of v0.1.x. This document describes v0.2.0.0 only.

## 1. Overview

WKC Protocol is a Bluetooth Low Energy (BLE) application-layer protocol used to
communicate between a mobile phone (the *controller*) and a smart Kigurumi
mask (the *peripheral*). It lets the phone:

* control the mask UI via directional / menu key codes,
* synchronise the device's real-time clock,
* read and modify the device's *shortcut* table (quick actions),
* read and modify the device's *settings* table (device info + device settings).

For ease of use on the mobile side, the protocol does **not** use BLE native pairing. Instead, it employs a custom application-layer authentication mechanism based on RSA-2048 (RSA-OAEP with SHA-256). The authentication handshake also negotiates a session key, after which the whole command channel is encrypted with **AES-256-GCM**.

This specification is platform-agnostic. Any mobile operating system, technology stack, embedded platform, or Bluetooth stack that conforms to the rules described herein can communicate successfully.

The mask must support the following features:

* **OSD** display
* support **BLE 5.0 extended advertising**

The reference implementations are:

* **Embedded:** ESP-IDF platform (`main/protocol/` in the [WKCLite](https://github.com/l-thoms/WKCLite) repository).
* **Phone:** Android .NET MAUI app ([WKCCommunicator](https://github.com/l-thoms/WKCCommunicator) repository).

## 2. Versioning

| Field | Value |
|-------|-------|
| Protocol version | `v0.2.0.0` |
| Protocol version bytes | `0x00 0x02 0x00 0x00` (major, minor, patch, build) |
| Version address | Broadcast in the advertising manufacturer data (see §4.2) |

The version is a 4-byte field: byte `0` = major, byte `1` = minor, byte `2` =
patch, byte `3` = build. The *minor* byte is used for feature detection: a
controller identifies a device conforming to this specification by `minor >= 2`.
Devices reporting `minor <= 1` implement an earlier protocol and are not
compatible with this document.

## 3. GATT Service

The device exposes a single primary BLE GATT service on the **16-bit UUID `0xA000`**
with two characteristics.

| Role | UUID | Operations | Purpose |
|------|------|-----------|---------|
| Service | `0xA000` | — | WKC Protocol service |
| Security characteristic | `0xA001` | Read, Write, Notify | Pairing & authentication |
| Command characteristic | `0xA002` | Read, Write, Notify | Command execution & output |

Rights enforcement:

* The **security** characteristic is always readable/writable (pairing must be
  possible before any authorization exists).
* The **command** characteristic is only readable/writable **after** a device has
  been successfully authenticated. The peripheral rejects unauthorised access
  with the BLE ATT error `Read Not Permitted` / `Write Not Permitted`.
* The *contents* written to and read from both characteristics (other than the
  RSA public key itself) are protected by the session encryption described in
  §6.7.

## 4. Device Discovery (Advertising)

The peripheral advertises using **extended advertising** and is **connectable**.
A scanning controller discovers and filters WKC devices using the following data:

* The **Appearance** AD type equals `0x3b1e` (little-endian bytes `1e 3b`). \
   `0x3b1e` spells "WKC": `22·26² + 10·26 + 2 = 15134 = 0x3b1e`.

### 4.1 Advertising AD types

| AD type | Value / content |
|---------|-----------------|
| Flags | General discoverable, BR/EDR not supported |
| Complete Local Name | The configured device name (`device_name`) |
| Appearance | `0x3b1e` (WKC) |
| LE Role | Peripheral (`0x00`) |
| Manufacturer Specific Data | See §4.2 |

### 4.2 Manufacturer Specific Data format

```
+---------+---------+---------+---------+--------+--------+------+
| Head[0] | Head[1] | Ver[0]  | Ver[1]  | Ver[2] | Ver[3] | TLV blocks ...
+---------+---------+---------+---------+--------+--------+------+
   head (2 bytes)      protocol version (4 bytes)
```

* `head`: No fixed requirements. Developers can use it to label their own solutions.
* `Ver[0..3]`: protocol version, e.g. `00 02 00 00`.

Following the 6 header bytes is a sequence of TLV (type-length-value) blocks.
Each block is:

```
+-------------+----------+------------------+
| length (1B) | type (1B)| data (length-1 B)|
+-------------+----------+------------------+
```

Where `length` = `1 + byte-length(data)`, and `type` selects the field:

| Type | Field | Meaning |
|------|-------|---------|
| `0x00` | Owner | The device owner's name |
| `0x01` | Character | The character name |
| `0x02` | Manufacturer | The manufacturer name |
| `0x03` | Device model | The device model string |

All string data is UTF-8 encoded.

## 5. Connecting

1. The controller connects to the peripheral's BLE address.
2. It’s recommended to request the **MTU** to **`240`**.
3. The controller locates the GATT service `0xA000` and the two characteristics.

## 6. Pairing & Security

Pairing intentionally does **not** use the BLE native pairing/bonding flow.
Instead it uses a custom, application-layer challenge/response so that the phone
experience is simple and uniform across platforms. The same handshake that
authenticates the controller also establishes the session key used to encrypt
the command channel.

### 6.1 Keys

* On startup the peripheral generates an **RSA-2048** key pair.
* The public key is exported and exposed via a **Read** on the security
  characteristic (`0xA001`).
* The private key never leaves the device.
* Pairing encryption/hash scheme: **RSA / OAEP / SHA-256** (`RSA-OAEP` with `SHA-256`).
* The controller generates a random **32-byte AES-256** session key during each
  handshake and delivers it to the peripheral inside the encrypted verify
  message. From that point the command channel is encrypted with
  **AES-GCM** (see §6.7).

### 6.2 Passkey

* Each time a BLE connection is established, the peripheral generates a random
  6-digit **passkey** (`000000` … `999999`).
* The peripheral displays this passkey on its own screen (e.g. a toast), so the
  user can read it and type it into the phone.
* The passkey is regenerated on every new connection.

### 6.3 Pairing flow (first-time connection)

```
Controller                                  Peripheral
   | 1. connect                                  |
   |-------------------------------------------->|
   | 2. Read security char (0xA001)              |
   |<------------------------------------------->|  returns RSA public key
   | 3. user enters the 6-digit passkey          |
   |    (shown on the peripheral's screen)       |
   | 4. build verify message (see below)         |
   | 5. encrypt with RSA-OAEP-SHA256             |
   | 6. Write result to security char            |
   |-------------------------------------------->|
   |                                             |  decrypt
   |                                             |  compare passkey hash
   |                                             |  store the 16-byte key
   |                                             |  import the 32-byte AES key
   | 7. notify outcome (0x00/0x01/0x02)          |
   |<--------------------------------------------|
   | 8. connection is now authorized             |
```

Step-by-step:

1. The controller **Reads** the security characteristic to obtain the peripheral's
   RSA public key.
2. The user reads the 6-digit passkey shown on the peripheral and enters it.
3. The controller generates a 16-byte *trust key* and a 32-byte *AES session key*,
   then builds the verify message:

   ```
   +--------+---------------------+------------------+------------------+---------------------+
   | 0x00   | hash (32 bytes)     | trust key (16 B) | AES key (32 B)   | timestamp (8 B)     |
   +--------+---------------------+------------------+------------------+---------------------+
   ```
   * `0x00`: marker for "new pairing".
   * `hash`: `SHA256( SHA256(public_key) ‖ SHA256(passkey) )`, where `passkey` is
     the 6-digit value encoded as a little-endian 32-bit integer (4 bytes).
   * `trust key`: 16 random bytes. The controller stores this as the device key.
   * `AES key`: 32 random bytes, to be used as the AES-256-GCM session key.
   * `timestamp`: current time in microseconds since `1970-01-01`, little-endian
     `uint64`.
4. The controller encrypts the message with **RSA-OAEP-SHA256** using the public
   key and **Writes** the ciphertext to the security characteristic.
5. The peripheral decrypts, checks the marker, and:
   * if the `hash` matches its own computation → stores the trust key in its
     trusted-key list, imports the AES session key, and responds **success**;
   * otherwise → responds **failed**.

### 6.4 Re-authentication flow (previously paired device)

A device that was already paired carries a previously agreed 16-byte trust key.
Instead of re-entering a passkey, the controller builds a shorter message (the
trust key itself is **not** transmitted, only its hash):

```
+--------+---------------------+------------------+---------------------+
| 0x01   | hash (32 bytes)     | AES key (32 B)   | timestamp (8 B)     |
+--------+---------------------+------------------+---------------------+
```

* `0x01`: marker for "re-authenticate".
* `hash`: `SHA256( SHA256(public_key) ‖ SHA256(trust_key) )`.
* `AES key`: a freshly generated 32-byte AES-256-GCM session key.
* `timestamp`: current time in microseconds since `1970-01-01`, little-endian `uint64`.

The peripheral recomputes the hash for each of its stored trusted keys and
accepts when one matches. This produces a seamless reconnection without asking
the user for a passkey.

### 6.5 Authentication outcome notification

The peripheral notifies the security characteristic with a single status byte:

| Value | Meaning |
|-------|---------|
| `0x00` | Success |
| `0x01` | Failed (passkey / key mismatch, or parse error) |
| `0x02` | Connection occupied (another device is already authorised) |

> Only **one** device may be authorised at a time. If the peripheral is already
> authorised to a different device, a new authentication attempt is rejected with
> `0x02`.

This status byte is wrapped in the AES-GCM session frame (see §6.7). Because the
session key is only established when authentication succeeds, a controller should
treat an undecryptable — or absent — notification as authentication failure.

### 6.6 Trusted-key storage

There is no strict limit on the number of trust keys stored on the peripheral —
the actual cap is up to the firmware developer's implementation. When a new key
is added, the list is shifted (newest first) and the oldest key is evicted. Keys
are persisted across reboots.

After a successful authentication the established connection is considered the
authorised connection, and the command characteristic becomes accessible.
On disconnect, authorisation is released, the session AES key is discarded, and
the peripheral returns to the advertising / pairing state.

### 6.7 Session encryption (AES-GCM)

Once a session key is established, every frame exchanged on the command
characteristic — commands (write), command output (read) and notifications — is
wrapped as follows (`‖` denotes concatenation):

```
+----------+---------------------------+-----------+
| IV       | ciphertext                | tag       |
| 12 bytes | (same length as plaintext)| 16 bytes  |
+----------+---------------------------+-----------+
plaintext = payload ‖ timestamp
```

* Cipher: **AES-256-GCM**, no additional authenticated data (AAD).
* `IV`: 12-byte nonce, generated randomly by the sender and prepended to the frame.
* `tag`: 16-byte authentication tag produced by GCM.
* `timestamp`: 8-byte little-endian integer, the sender's time in microseconds
  since `1970-01-01`.

Frames carry the timestamp for **anti-replay protection**: the receiver keeps the
timestamp of the last accepted frame and drops any frame whose timestamp is not
strictly greater. The full frame size is `12 + len(payload) + 8 + 16 = len(payload) + 36` bytes.

## 7. Command Protocol

After authentication, the controller drives the device by **Writing** commands to
the command characteristic (`0xA002`). Each command is carried inside the
AES-GCM frame described in §6.7.

### 7.1 Command frame

The plaintext command frame carried inside the encryption envelope is:

```
+-----------+------------------+
| cmd byte  | payload (0..N)   |
+-----------+------------------+
```

### 7.2 Commands

| Value | Name | Payload |
|-------|------|---------|
| `0x00` | NONE | — |
| `0x01` | KEY_CODE | `[keycode]` (see §10) |
| `0x02` | TIME_SYNC | *(deprecated)* `[year-2000] [month] [day] [hour] [min] [sec]` |
| `0x03` | READ_SHORTCUT_TABLE | — |
| `0x04` | READ_SHORTCUT_ITEM | item `name` (UTF-8) |
| `0x05` | WRITE_SHORTCUT | JSON object (see §8) |
| `0x06` | READ_SETTINGS_TABLE | — |
| `0x07` | READ_SETTINGS_ITEM | item `name` (UTF-8) |
| `0x08` | WRITE_SETTINGS | JSON object (see §8) |

### 7.3 Immediate result

For most commands the peripheral immediately notifies the command characteristic
with a **single status byte** (see §7.5). For *read* commands this byte only
indicates whether a payload was prepared; the payload itself is fetched via a
subsequent **Read** (see §9). The status byte is AES-GCM encrypted.

### 7.4 Command description

**KEY_CODE (`0x01`)**
Sends a single key code to the mask UI. Payload: one byte key code,
see §10.

**TIME_SYNC (`0x02`) — deprecated**
Setting the clock is now performed by the pairing handshake using the timestamp
field of the verify message (see §6.3 / §6.4). The peripheral still accepts this
command, but controllers should not rely on it. Its payload is six binary-integer bytes:

| Offset | Field | Range |
|--------|-------|-------|
| 0 | year − 2000 | e.g. `26` = 2026 |
| 1 | month | 1–12 |
| 2 | day | 1–31 |
| 3 | hour | 0–23 |
| 4 | minute | 0–59 |
| 5 | second | 0–59 |

A payload shorter than 6 bytes is rejected with `0x01`.

**READ_SHORTCUT_TABLE (`0x03`)**
Prepares the full shortcut table (JSON, see §8). The controller then Reads the
output (see §9).

**WRITE_SHORTCUT (`0x05`)**
Applies one or more shortcut values. Payload is a JSON object of
`{ "name": value }` pairs, e.g. `{"eye":2}`. See §8.4.

**READ_SETTINGS_TABLE (`0x06`)**
Prepares the full settings table (JSON). The controller then Reads the output.

**READ_SETTINGS_ITEM (`0x07`)**
Prepares a single item's value-only JSON. Payload is the item `name`.

**WRITE_SETTINGS (`0x08`)**
Applies one or more settings values. Payload is a JSON object, e.g.
`{"device_name":"WKC"}`.

### 7.5 Immediate result values

| Value | Meaning |
|-------|---------|
| `0x00` | Success (for read commands: payload prepared) |
| `0x01` | Failed (e.g. unknown item, invalid JSON) |

## 8. Table & JSON Schema

Shortcut and settings data are exchanged as JSON. The complete table is an array
of *groups*; each group has a `name`, a `display_name` and an array of `items`
with a `name`, a `display_name` and a typed `value`.

### 8.1 Table item types

| `type` string | Meaning |
|---------------|---------|
| `action` | A button / action; `options` lists the available actions |
| `switch` | A boolean toggle |
| `integer` | An integer value in `[min, max]` |
| `decimal` | A real value in `[min, max]` |
| `picker` | A selectable value; `options` lists the choices, `value` is the index |
| `string` | A UTF-8 string, max `length` bytes |

### 8.2 Full table (READ_*_TABLE)

The shortcut table is a single group named `shortcuts`:

```json
[
  {
    "name": "shortcuts",
    "display_name": "Shortcuts",
    "items": [
      { "name": "camera", "display_name": "Camera", "type": "action", "options": ["Open"] },
      { "name": "files",  "display_name": "Files",  "type": "action", "options": ["Open"] },
      { "name": "eye", "display_name": "Eye", "type": "integer", "min": 0, "max": 3, "value": 1 },
      { "name": "fan", "display_name": "Fan", "type": "integer", "min": 0, "max": 3, "value": 0 },
      { "name": "lock", "display_name": "Lock", "type": "picker", "options": ["Unlock", "Lock"], "value": 0 }
    ]
  }
]
```

The settings table contains three groups: `device_info`, `display_settings` and
`misc_settings`.

```json
[
  {
    "name": "device_info",
    "display_name": "Device info",
    "items": [
      { "name": "device_name", "display_name": "Device name", "type": "string", "length": 30, "value": "WKC Lite" },
      { "name": "owner",       "display_name": "Owner",       "type": "string", "length": 30, "value": "" },
      { "name": "character",   "display_name": "Character",   "type": "string", "length": 30, "value": "" },
      { "name": "manufacturer","display_name": "Manufacturer","type": "string", "length": 30, "value": "" }
    ]
  },
  {
    "name": "display_settings",
    "display_name": "Display settings",
    "items": [
      { "name": "screen_orientation", "display_name": "Screen orientation", "type": "picker", "options": ["Horizontal", "Vertical", "Vertical tiled"], "value": 0 },
      { "name": "output_mode",        "display_name": "Output mode",        "type": "picker", "options": ["Rising edge", "Falling edge", "Debug"], "value": 0 },
      { "name": "capture_card_output","display_name": "Capture output",     "type": "picker", "options": ["Screen 1", "Screen 2"], "value": 0 },
      { "name": "capture_with_osd",   "display_name": "Capture with OSD",   "type": "switch", "value": false }
    ]
  },
  {
    "name": "misc_settings",
    "display_name": "Misc settings",
    "items": [
      { "name": "power_save", "display_name": "Power save", "type": "picker", "options": ["Never", "1 min", "5 min", "10 min"], "value": 0 },
      { "name": "keep_advertise", "display_name": "Keep advertising", "type": "switch", "value": false },
      { "name": "remember_peripherals", "display_name": "Remember peripherals", "type": "switch", "value": false },
      { "name": "homepage_status_bar_position", "display_name": "Home status bar position", "type": "picker", "options": ["Top", "Bottom"], "value": 0 }
    ]
  }
]
```

Field reference:

| Field | Type | Present for | Meaning |
|-------|------|-------------|---------|
| `name` | string | all | Machine identifier (used in writes / item reads) |
| `display_name` | string | table output | Human-readable label (groups and items) |
| `type` | string | table output | `action` / `switch` / `integer` / `decimal` / `picker` / `string` |
| `options` | string[] | `action`, `picker` | Available choices |
| `min` | number | `integer`, `decimal` | Lower bound |
| `max` | number | `integer`, `decimal` | Upper bound |
| `value` | see type | all | Current value (see §8.3 / §8.5) |
| `length` | number | `string` | Max byte length |

### 8.3 Value-only output (READ_*_ITEM)

Reading a single item returns a reduced object containing `name` and `value`
(plus `options` for `action`):

```json
{ "name": "eye", "value": 2 }
```

### 8.4 Write payload (WRITE_SHORTCUT / WRITE_SETTINGS)

A write is a JSON object mapping item `name` to its new value:

```json
{ "eye": 2 }
{ "device_name": "WKC Lite" }
{ "capture_with_osd": true }
{ "output_mode": 1 }
```

Multiple keys may be combined in one object. `value` encoding follows the item
type: `boolean` for `switch`, `number` for `integer`/`decimal`/`picker` (index),
`string` for `string`.

## 9. Reading Command Output

Because some phone platforms (e.g. Android) do not support BLE long reads
reliably, command output is **chunked**. After a *read* command the controller
performs one or more **Read**s of the command characteristic until the final
chunk is reached.

Each Read returns one chunk, whose decrypted plaintext is:

```
+--------+------------------+
| flag   | payload (N bytes)|
+--------+------------------+
```

* `flag == 0x00` → last chunk.
* `flag == 0x01` → more chunks follow; perform another Read.

Each chunk is carried in its own AES-GCM frame (see §6.7). The controller
decrypts each frame, then concatenates the payload bytes of all chunks
(skipping each chunk's flag byte) to obtain the full UTF-8 JSON document.

## 10. Key Codes

The `KEY_CODE` command payload is a single byte:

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

### 11.1 Security characteristic

The peripheral notifies a single byte indicating the authentication outcome
(see §6.5): `0x00` success, `0x01` failed, `0x02` connection occupied.
This notification is AES-GCM encrypted with the session key.

### 11.2 Command characteristic — update required

When a value that the controller may be displaying changes on the device (e.g.
the user changed a setting directly on the mask), the peripheral notifies
the command characteristic with:

```
+--------+------------------+
| 0x10   | item name (UTF-8)|
+--------+------------------+
```

The controller should refresh the item whose `name` is carried in the payload.
`0x10` is the *update-required* marker (distinct from the result values in §7.5).
The notification is AES-GCM encrypted.

## 12. Implementation Notes

### 12.1 Reference: embedded (ESP32-S3)

Location: `main/protocol/` in the WKCLite repository.

* Advertising & GATT: NimBLE (host stack) with extended advertising.
* Security: PSA Crypto, RSA-2048, `RSA-OAEP` with `SHA-256`, plus
  AES-256-GCM session encryption.
* Advertising interval: 480–520 ms; connectable.
* The peripheral keeps advertising while connected when the `keep_advertise`
  setting is enabled.

### 12.2 Reference: phone (Android .NET MAUI)

Location: `WkcCommunicator` repository; BLE via `Plugin.BLE`.

* Requests MTU 240 on connect.
* Filters scanned devices by Appearance `0x3b1e` and parses the manufacturer data
  for version, owner, character, manufacturer and model.
* Pairing: `RSA.Create()` + `ImportRSAPublicKey` + `Encrypt(..., OaepSHA256)`.
* Session encryption: `System.Security.Cryptography.AesGcm` with a 12-byte nonce.
* Requests/RSA helpers are serialised through a request queue to avoid concurrent
  characteristic access.

### 12.3 Platform independence

Any controller that implements the following is a valid WKC controller:

* BLE client capable of service `0xA000` discovery;
* RSA-OAEP-SHA256 encryption of the verify message, including session key
  negotiation;
* AES-256-GCM encryption/decryption of the command channel;
* reading/writing/notifying the two characteristics per this document.

Any peripheral that implements the following is a valid WKC peripheral:

* BLE server exposing service `0xA000` with the two characteristics;
* advertising Appearance `0x3b1e` and the manufacturer data block;
* RSA-2048 private key + passkey verification + trusted-key storage;
* AES-256-GCM session encryption;
* command handling and table output per this document.

---