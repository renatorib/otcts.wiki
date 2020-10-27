## Introduction

If you don't know nothing about binary, bytes and all those types, here is a (very basic) brief:
Each byte have 8 bits, like this: `00100101`. To a better visualization we don't use 0 and 1s. Instead, we use the hex representation of the number. So instead of `00100101` we use `0x25` (both represents number 37 in our traditional base 10). So `00000000` is `0x00` while `11111111` is `0xff`. With a byte we can have a number between 0 to 255 (`0x00` to `0xff`), for unsigned ints. We call it `uint8`. With 2 bytes combined we can have a number between 0 to 65535 (`0x0000` to `0xffff`), for unsigned ints. We call it uint16. And with 4 bytes combined we can have a number between 0 to 4294967295 (`0x00000000` to `0xffffffff`), for unsigned ints. We call it uint32. For signed ints, we have almost the same logic, but we include negative numbers and a different max range.

Ok, so we have:
```
Unsigned:
uint8  > 1 byte  ( 8 bits) > 0 to 255
uint16 > 2 bytes (16 bits) > 0 to 65535
uint32 > 4 bytes (32 bits) > 0 to 4294967295

Signed:
int8   > 1 byte  ( 8 bits) > -128 to 127
int16  > 2 bytes (16 bits) > -32768 to 32767
int32  > 4 bytes (32 bits) > -2147483648 to 2147483647
```

For texts we have a simpler logic. Each byte is a number that represents a character. So, if we decide to read a text, and the next byte is 0x61 (97), it is the letter `a`. You can easily find a table for the code > letter searching for UTF-8 on the internet. Generally in open tibia, when we know we will start a string, the first byte contains the number of next bytes will make part the string.

Ok. Introducted. Let's start.

## Packets

Client and server send packets each other over TCP connection. Each packet is a sequence of bytes. We need to "decodify" those packets to understand the message. Generally, the first byte/bytes (after decrypting RSA, extracting headers, etc) tells to the other side what kind of message it is. We will call it "operation code". Then, to understand the next bytes we need prior knowledge of each operation code to find out what each proceeding byte means, otherwise it is just random numbers. For example, in a packet message from client to server, if the first byte is 120 (`0x78`), it means that a player has tried to throw some item somewhere. The next 5 bytes are the "from" position. The origin of the item. Two bytes for the X, two bytes for the Y and one byte for the Z. Then, the next two bytes represent the clientId, and next byte the stackpos of the item player had been thrown. The next 5 bytes are the "to" position. Where the player threw the item. And finally, the last byte tells the count of the item, because the player can take a stack of 100 gold and throw only 50 to another sqm, for example.
So we have this structure to the throw action:

```
uint8  opcode   -- in this case always 0x78 // 120
uint16 fromX
uint16 fromY
uint8  fromZ
uint16 clientId -- id of the item described in Tibia.dat
uint8  stackpos -- index of item in tile stack
uint16 toX
uint16 toY
uint8  toZ
uint8  count
```

Ah, nice. Now we are able to understand what to do when server receive this message:
(this example ignores the headers bytes and assumes it is decrypted) 
```cpp
<Buffer 78 00 64 00 64 07 0b d7 01 00 64 00 65 07 02>
```

Let's read it.
```cpp
uint8  opcode    = <0x78>      => 120
uint16 fromX     = <0x00 0x64> => 100
uint16 fromY     = <0x00 0x64> => 100
uint8  fromZ     = <0x07>      => 7
uint16 clientId  = <0x0b 0xd7> => 3031
uint8  stackpos  = <0x01>      => 1
uint16 toX       = <0x00 0x64> => 100
uint16 toY       = <0x00 0x65> => 101
uint8  toZ       = <0x07>      => 7
uint8  count     = <0x02>      => 2
```

3031 is the cliend id of gold coin. So, now we can understand that the player moved 2 gold coins from the position 100, 100, 7 to the position 100, 101, 7. The stackpos of the gold coin item is 1, what means that we are able to distinguish what pile of gold coin we need to modify if there's more than 1 pile of gold coin in the same position/tile.

### Packet Strucutre

One thing I didn't mention is that before the "body bytes", there are some "header bytes". It is responsible to give some information (the real size of packet, protocol id, etc.) and some integrity checks on the packet (ensure that there was no corruption or loss of data during transmission) via checksum.

```cpp
uint16 packetSize
uint32 checksum
-- the rest of the bytes is the body
```

`packetSize` disregards itself in the count. So if you receive a message with 407 bytes, it will say 405 as this info is stored in 2 bytes.

There's also a difference in the first packet received from the rest. The first one will have more informations like the operation system used, protocol version, dat, spr and pic signatures.

#### First packet

The first packet (when we make the connection) is different from others. It contains information about a 

It's the first received packet structure:
```cpp
-- header bytes
uint16 packetSize
uint32 checksum
uint8  protocolId
-- body bytes
uint16 clientOS
uint16 clientVersion
uint32 protocolVersion
uint32 datSignature
uint32 sprSignature
uint32 picSignature
uint8  x                -- zero byte, unknown
string rsa              -- the next 128 bytes are RSA string encoded in utf-8 table
```

#### Xtea and RSA

_Lack of information_

## Operation Codes for client->server

| Value | Byte | Action | Description |
|---|---|---|---|
| 20 | 0x14 | Logout |  |
| 29 | 0x1d | Ping Back |  |
| 30 | 0x1e | Ping |  |
| 100 | 0x64 | Auto Walk |  |
| 101 | 0x65 | Move North |  |
| 102 | 0x66 | MoveEast |  |
| 103 | 0x67 | Move South |  |
| 104 | 0x68 | Move West |  |
| 105 | 0x69 | Stop Auto Walk |  |
| 106 | 0x6a | Move NorthEast |  |
| 107 | 0x6b | Move SouthEast |  |
| 108 | 0x6c | Move SouthWest |  |
| 109 | 0x6d | Move NorthWest |  |
| 111 | 0x6f | Turn North |  |
| 112 | 0x70 | Turn East |  |
| 113 | 0x71 | Turn South |  |
| 114 | 0x72 | Turn West |  |
| 119 | 0x77 | Equip Item |  |
| 120 | 0x78 | Throw Item |  |
| 121 | 0x79 | Look in Shop |  |
| 122 | 0x7a | Buy in Shop |  |
| 123 | 0x7b | Sell in Shop |  |
| 124 | 0x7c | Close Shop |  |
| 125 | 0x7d | Request Trade |  |
| 126 | 0x7e | Look in Trade |  |
| 127 | 0x7f | Accept Trade |  |
| 128 | 0x80 | Close Trade |  |
| 130 | 0x82 | Use Item |  |
| 131 | 0x83 | Use Item Ex |  |
| 132 | 0x84 | Use with Creature |  |
| 133 | 0x85 | Rotate Item |  |
| 135 | 0x87 | Close Container |  |
| 136 | 0x88 | Back in Container |  |
| 137 | 0x89 | Text Window |  |
| 138 | 0x8a | House Window |  |
| 139 | 0x8b | Wrap Item |  |
| 140 | 0x8c | Look at |  |
| 141 | 0x8d | Look in Battle List |  |
| 142 | 0x8e | Join Agression |  |
| 150 | 0x96 | Say |  |
| 151 | 0x97 | Request Channels |  |
| 152 | 0x98 | Open Channel |  |
| 153 | 0x99 | Close Channel |  |
| 154 | 0x9a | Open Private Channel |  |
| 158 | 0x9e | Close Npc Channel |  |
| 160 | 0xa0 | Fight Modes |  |
| 161 | 0xa1 | Attack |  |
| 162 | 0xa2 | Follow |  |
| 163 | 0xa3 | Invite Party |  |
| 164 | 0xa4 | Join Party  |  |
| 165 | 0xa5 | Revoke Party Invite  |  |
| 166 | 0xa6 | Pass Party Leadership |  |
| 167 | 0xa7 | Leave Party |  |
| 168 | 0xa8 | Enable Party Shared Exp |  |
| 170 | 0xaa | Create Private Channel |  |
| 171 | 0xab | Channel Invite |  |
| 172 | 0xac | Channel Exclude |  |
| 190 | 0xbe | Cancel Attack and Follow |  |
| 201 | 0xc9 | Update Tile  |  |
| 202 | 0xca | Update Container |  |
| 203 | 0xcb | Browse Field |  |
| 204 | 0xcc | Seek in Container |  |
| 210 | 0xd2 | Show Set Outfit |  |
| 211 | 0xd3 | Set Outfit |  |
| 212 | 0xd4 | Toggle Mount |  |
| 220 | 0xdc | Add Vip  |  |
| 221 | 0xdd | Remove Vip |  |
| 222 | 0xde | Edit Vip |  |
| 230 | 0xe6 | Bug Report |  |
| 231 | 0xe7 | Thank You |  |
| 232 | 0xe8 | Debug Assert |  |
| 240 | 0xf0 | Show Quest Log |  |
| 241 | 0xf1 | Quest Line |  |
| 242 | 0xf2 | Rule Violation Report |  |
| 243 | 0xf3 | Get Object Info |  |
| 244 | 0xf4 | Market Leave |  |
| 245 | 0xf5 | Market Browse |  |
| 246 | 0xf6 | Market Create Offer |  |
| 247 | 0xf7 | Market Cancel Offer |  |
| 248 | 0xf8 | Market Accept Offer |  |
| 249 | 0xf9 | Modal Window Answer |  |
| 250 | 0xfa | Open Store |  |
| 251 | 0xfb | Request Store Offers |  |
| 252 | 0xfc | Buy Store Offer |  |
| 253 | 0xfd | Open Transaction History |  |
| 254 | 0xfe | Request Transaction History |  |
 

## Operation Codes for server->client

| Value | Byte | Action | Description |
|---|---|---|---|
| 100 | 0x64 | Full Map |  |
| 101 | 0x65 | Map Top Row |  |
| 102 | 0x66 | Map Right Row |  |
| 103 | 0x67 | Map Bottom Row |  |
| 104 | 0x68 | Map Left Row |  |
| 105 | 0x69 | Update Tile |  |
| 106 | 0x6A | Create on Map |  |
| 107 | 0x6B | Change on Map |  |
| 108 | 0x6C | Delete on Map |  |
| 109 | 0x6D | Move Creature |  |
| 110 | 0x6E | Open Container |  |
| 111 | 0x6F | Close Container |  |
| 112 | 0x70 | Create Container |  |
| 113 | 0x71 | Change in Container |  |
| 114 | 0x72 | Delete in Container |  |
| 120 | 0x78 | Set Inventory |  |
| 121 | 0x79 | Delete Inventory |  |
| 122 | 0x7A | Open Npc Trade |  |
| 123 | 0x7B | Player Goods |  |
| 124 | 0x7C | Close Npc Trade |  |
| 125 | 0x7D | Own Trade |  |
| 126 | 0x7E | Counter Trade |  |
| 127 | 0x7F | Close Trade |  |
| 130 | 0x82 | Ambient |  |
| 131 | 0x83 | Graphical Effect |  |
| 132 | 0x84 | Text Effect |  |
| 133 | 0x85 | Missile Effect |  |
| 134 | 0x86 | Mark Creature |  |
| 135 | 0x87 | Trappers |  |
| 140 | 0x8C | Creature Health |  |
| 141 | 0x8D | Creature Light |  |
| 142 | 0x8E | Creature Outfit |  |
| 143 | 0x8F | Creature Speed |  |
| 144 | 0x90 | Creature Skull |  |
| 145 | 0x91 | Creature Party |  |
| 146 | 0x92 | Creature Unpass |  |
| 147 | 0x93 | Creature Marks |  |
| 148 | 0x94 | Player Helpers |  |
| 149 | 0x95 | Creature Type |  |
| 150 | 0x96 | Edit Text |  |
| 151 | 0x97 | Edit List |  |
| 156 | 0x9C | Blessings |  |
| 157 | 0x9D | Preset |  |
| 158 | 0x9E | Premium Trigger |  |
| 159 | 0x9F | Player Data Basic |  |
| 160 | 0xA0 | Player Data |  |
| 161 | 0xA1 | Player Skills |  |
| 162 | 0xA2 | Player State |  |
| 163 | 0xA3 | Clear Target |  |
| 164 | 0xA4 | Spell Delay |  |
| 165 | 0xA5 | Spell Group Delay |  |
| 166 | 0xA6 | Multi Use Delay |  |
| 167 | 0xA7 | Player Modes |  |
| 168 | 0xA8 | Set Store Deep Link |  |
| 170 | 0xAA | Talk |  |
| 171 | 0xAB | Channels |  |
| 172 | 0xAC | Open Channel |  |
| 173 | 0xAD | Open Private Channel |  |
| 174 | 0xAE | Rule Violation Channel |  |
| 175 | 0xAF | Rule Violation Remove |  |
| 176 | 0xB0 | Rule Violation Cancel |  |
| 177 | 0xB1 | Rule Violation Lock |  |
| 178 | 0xB2 | Open Own Channel |  |
| 179 | 0xB3 | Close Channel |  |
| 180 | 0xB4 | Text Message |  |
| 181 | 0xB5 | Cancel Walk |  |
| 182 | 0xB6 | Walk Wait |  |
| 183 | 0xB7 | Unjustified Stats |  |
| 184 | 0xB8 | Pvp Situations |  |
| 190 | 0xBE | Floor Change Up |  |
| 191 | 0xBF | Floor Change Down |  |
| 200 | 0xC8 | Choose Outfit |  |
| 210 | 0xD2 | Vip Add |  |
| 211 | 0xD3 | Vip State |  |
| 212 | 0xD4 | Vip Logout |  |
| 220 | 0xDC | Tutorial Hint |  |
| 221 | 0xDD | Automap Flag |  |
| 223 | 0xDF | Coin Balance |  |
| 224 | 0xE0 | Store Error |  |
| 225 | 0xE1 | Request Purchase Data |  |
| 240 | 0xF0 | Quest Log |  |
| 241 | 0xF1 | Quest Line |  |
| 242 | 0xF2 | Coin Balance Updating |  |
| 243 | 0xF3 | Channel Event |  |
| 244 | 0xF4 | Item Info |  |
| 245 | 0xF5 | Player Inventory |  |
| 246 | 0xF6 | Market Enter |  |
| 247 | 0xF7 | Market Leave |  |
| 248 | 0xF8 | Market Detail |  |
| 249 | 0xF9 | Market Browse |  |
| 250 | 0xFA | Modal Dialog |  |
| 251 | 0xFB | Store |  |
| 252 | 0xFC | Store Offers |  |
| 253 | 0xFD | Store Transaction History |  |
| 254 | 0xFE | Store Complete Purchase |  |
