[Home](Home) › [All Categories](Categories) › [sys/win](Category-Sys-Win) › [sys/win/dmi](SysWin-Dmi) › **CBiosTable**

# CBiosTable

Loads the SMBIOS firmware tables and reads the strings and numbers of one structure.

The firmware describes the hardware as a run of SMBIOS structures, each with a **type** number:
0 for the BIOS, 1 for the system, 2 for the motherboard, 3 for the chassis, 4 for a processor,
17 for a memory device, and so on. A structure is a formatted area of fields at fixed offsets
followed by its strings. A field that holds text holds a string *number* (1 for the first string
after the formatted area, 2 for the second, 0 for none), and [GetString](#getstring) follows
it to the text.

A `CBiosTable` is created for one type. The constructor copies the whole SMBIOS table from
Windows and keeps a pointer to the **first** structure of that type; the getters read fields of
that structure by their offset in the [SMBIOS specification](https://www.dmtf.org/standards/smbios).
The table of [common fields](#common-fields) below lists the offsets most programs need.

What to keep in mind:

- **Missing is quiet.** When Windows cannot supply the table or the firmware has no structure of
  the type, every getter returns 0 or an empty string. [GetTable](#gettable) returns 0 then;
  test it to tell "no structure" from "a field that is 0".
- **The first structure only.** A machine with two processors or four memory modules has two or
  four structures of that type; `CBiosTable` reads the first.
- **Offsets are not checked** by the number getters. A field added by a later version of the
  specification is past the end of an older firmware's structure, and reading it returns
  whatever follows. Compare the offset with `GetTable()->Length` first when the field is from
  SMBIOS 2.4 or later. [GetString](#getstring) does check.
- **`GetByte` is signed.** A byte of `&h80` or more comes back negative from
  [GetByte](#getbyte): 255 is −1. Use [GetUByte](#getubyte) for values up to 255.
- **Strings keep their padding.** Some firmware pads a string with spaces, the processor name
  most often; `trim` it.

The object frees the copy of the table when it goes out of scope. A temporary such as
`CBiosTable( 0 ).GetString( &h04 )` loads the whole table for one field; to read several fields
of a type, keep one object.

## Importing

```freebasic
#import "sys/win"
#import "sys/win/dmi"
using win, dmi
```

## Example

Reads the first processor and the chassis:

```freebasic
#import "sys/win"
#import "sys/win/dmi"
using win, dmi

dim cpu as CBiosTable = 4
if cpu.GetTable() = 0 then
    print "this firmware has no processor information"
else
    print "socket:    "; cpu.GetString( &h04 )
    print "maker:     "; cpu.GetString( &h07 )
    print "model:     "; trim( cpu.GetString( &h10 ) )
    print "cores:    "; cpu.GetUByte( &h23 ); ", threads:"; cpu.GetUByte( &h25 )
    print "max speed:"; cpu.GetWord( &h14 ); " MHz"
    print "id:        "; hex( cpu.GetQWord( &h08 ), 16 )
end if

dim chassis as CBiosTable = 3
print "chassis type:"; chassis.GetUByte( &h05, &h7F )
```

On one desktop it prints:

```text
socket:    AM5
maker:     Advanced Micro Devices, Inc.
model:     AMD Ryzen 9 7950X3D 16-Core Processor
cores:    16, threads:32
max speed:5750 MHz
id:        178BFBFF00A60F12
chassis type:3
```

Chassis type 3 is a desktop; the specification lists the others (9 a laptop, 10 a notebook,
17 a main server chassis …).

## Members

| Member | Does |
| --- | --- |
| [Constructor](#constructor) | Loads the SMBIOS table and finds the first structure of a type. |
| [Destructor](#destructor) | Frees the copy of the table. |
| [GetTable](#gettable) | Returns a pointer to the structure found, or 0. |
| [FindTable](#findtable) | Finds the first structure of another type in the same table. |
| [GetString](#getstring) | Returns the text of a string field. |
| [GetByte](#getbyte) | Returns a byte field, signed, optionally masked. |
| [GetUByte](#getubyte) | Returns a byte field, unsigned, optionally masked. |
| [GetWord](#getword) | Returns a 16-bit field. |
| [GetDWord](#getdword) | Returns a 32-bit field. |
| [GetQWord](#getqword) | Returns a 64-bit field. |

## Common fields

Offsets are hexadecimal, as in the specification; the version is the first SMBIOS version that
has the field.

| Type | Offset | Field | Read with | Version |
| --- | --- | --- | --- | --- |
| 0 BIOS | `&h04` | Vendor | `GetString` | 2.0 |
| 0 | `&h05` | Version | `GetString` | 2.0 |
| 0 | `&h08` | Release date, `mm/dd/yyyy` | `GetString` | 2.0 |
| 0 | `&h09` | ROM size, (n + 1) × 64 KB; `&hFF` means see `&h18` | `GetUByte` | 2.0 |
| 0 | `&h0A` | Characteristics, bit flags | `GetQWord` | 2.0 |
| 0 | `&h12`, `&h13` | Characteristics extension bytes | `GetUByte` | 2.4 |
| 0 | `&h18` | Extended ROM size: bits 0–13 the size, bits 14–15 the unit (0 MB, 1 GB) | `GetWord` | 3.1 |
| 1 System | `&h04` | Manufacturer | `GetString` | 2.0 |
| 1 | `&h05` | Product name | `GetString` | 2.0 |
| 1 | `&h06` | Version | `GetString` | 2.0 |
| 1 | `&h07` | Serial number | `GetString` | 2.0 |
| 1 | `&h08` | UUID, 16 bytes; see [SMBIOS_GetSystemUUID](SysWin-Dmi-Firmware#smbios_getsystemuuid) | — | 2.1 |
| 1 | `&h18` | Wake-up type | `GetUByte` | 2.1 |
| 1 | `&h19` | SKU number | `GetString` | 2.4 |
| 1 | `&h1A` | Family | `GetString` | 2.4 |
| 2 Baseboard | `&h04` | Manufacturer | `GetString` | — |
| 2 | `&h05` | Product | `GetString` | — |
| 2 | `&h06` | Version | `GetString` | — |
| 2 | `&h07` | Serial number | `GetString` | — |
| 2 | `&h08` | Asset tag | `GetString` | — |
| 3 Chassis | `&h04` | Manufacturer | `GetString` | 2.0 |
| 3 | `&h05` | Type in bits 0–6 (mask `&h7F`), a lock in bit 7 (mask `&h80`) | `GetUByte` | 2.0 |
| 3 | `&h06` | Version | `GetString` | 2.0 |
| 3 | `&h07` | Serial number | `GetString` | 2.0 |
| 3 | `&h08` | Asset tag | `GetString` | 2.0 |
| 4 Processor | `&h04` | Socket | `GetString` | 2.0 |
| 4 | `&h05` | Processor type | `GetUByte` | 2.0 |
| 4 | `&h06` | Family | `GetUByte` | 2.0 |
| 4 | `&h07` | Manufacturer | `GetString` | 2.0 |
| 4 | `&h08` | Processor ID, 8 bytes (what `CPUID` reports) | `GetQWord` | 2.0 |
| 4 | `&h10` | Version, the processor's name | `GetString` | 2.0 |
| 4 | `&h12` | External clock, MHz | `GetWord` | 2.0 |
| 4 | `&h14` | Maximum speed, MHz | `GetWord` | 2.0 |
| 4 | `&h16` | Current speed, MHz | `GetWord` | 2.0 |
| 4 | `&h20` | Serial number | `GetString` | 2.3 |
| 4 | `&h21` | Asset tag | `GetString` | 2.3 |
| 4 | `&h22` | Part number | `GetString` | 2.3 |
| 4 | `&h23` | Core count | `GetUByte` | 2.5 |
| 4 | `&h25` | Thread count | `GetUByte` | 2.5 |
| 17 Memory device | `&h10` | Device locator, the slot's label | `GetString` | 2.1 |
| 17 | `&h11` | Bank locator | `GetString` | 2.1 |
| 17 | `&h17` | Manufacturer | `GetString` | 2.3 |
| 17 | `&h18` | Serial number | `GetString` | 2.3 |
| 17 | `&h19` | Asset tag | `GetString` | 2.3 |
| 17 | `&h1A` | Part number | `GetString` | 2.3 |

The bits of the BIOS characteristics are listed on the
[firmware functions](SysWin-Dmi-Firmware#bios-characteristics) page.

## Reference

### Constructor

```freebasic
constructor( byval wantedType as byte )
```

Copies the SMBIOS table with `GetSystemFirmwareTable` (provider `RSMB`) and finds the first
structure of type `wantedType`. If the table cannot be read or has no structure of that type,
the object is empty: [GetTable](#gettable) returns 0 and every getter 0 or "".

| Parameter | Meaning |
| --- | --- |
| `wantedType` | The SMBIOS structure type, 0 to 127. |

**Example**

```freebasic
dim bios as CBiosTable = 0
print bios.GetString( &h04 )

print CBiosTable( 1 ).GetString( &h05 )   ' a temporary, for one field
```

Microsoft Learn: [GetSystemFirmwareTable](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-getsystemfirmwaretable)

### Destructor

```freebasic
destructor
```

Frees the copy of the SMBIOS table. A pointer returned by [GetTable](#gettable) points into it
and is not valid afterwards.

### GetTable

```freebasic
function GetTable() as RawSMBIOSTable ptr
```

Returns a pointer to the structure found: its [header](SysWin-Dmi-Firmware#rawsmbiostable)
gives the type, the length of the formatted area and the handle, and the fields follow it.

**Returns** the pointer, or 0 if no structure was found.

**Example**

```freebasic
dim mem as CBiosTable = 17
dim p as RawSMBIOSTable ptr = mem.GetTable()
if p then print "memory device structure,"; p->Length; " bytes, handle"; p->Handle
```

### FindTable

```freebasic
function FindTable( byval wantedType as byte ) as boolean
```

Finds the first structure of another type in the table the object already holds, and makes it
the one the getters read. The constructor calls it; call it to read several types from one copy
of the table.

| Parameter | Meaning |
| --- | --- |
| `wantedType` | The SMBIOS structure type. |

**Returns** `true` if a structure of that type was found. On `false` the getters keep reading
the structure found before.

**Example**

```freebasic
dim t as CBiosTable = 0
print "BIOS:  "; t.GetString( &h04 )
if t.FindTable( 2 ) then print "board: "; t.GetString( &h05 )
```

### GetString

```freebasic
function GetString( byval offset as long ) as string
```

Reads the string number stored in the byte at `offset` and returns that string from the
structure's string area.

| Parameter | Meaning |
| --- | --- |
| `offset` | The offset of a string field in the formatted area. |

**Returns** the text as the firmware stored it, or "" if there is no structure, the offset is
past the formatted area, or the field's string number is 0.

**Example**

```freebasic
print "serial number: "; CBiosTable( 1 ).GetString( &h07 )
```

### GetByte

```freebasic
function GetByte( byval offset as long ) as byte
function GetByte( byval offset as long, byval bitAnd as byte ) as byte
```

Returns the byte at `offset`, as a signed `byte`: values from `&h80` up come back negative. With
`bitAnd` the byte is masked with it first.

| Parameter | Meaning |
| --- | --- |
| `offset` | The offset of the field. |
| `bitAnd` | A mask to `and` the byte with. |

**Returns** the byte, or 0 if there is no structure.

**Example**

```freebasic
if CBiosTable( 3 ).GetByte( &h05, &h80 ) then print "the chassis has a lock"
```

### GetUByte

```freebasic
function GetUByte( byval offset as long ) as ubyte
function GetUByte( byval offset as long, byval bitAnd as byte ) as ubyte
```

Returns the byte at `offset` as an unsigned value from 0 to 255. With `bitAnd` the byte is
masked with it first.

| Parameter | Meaning |
| --- | --- |
| `offset` | The offset of the field. |
| `bitAnd` | A mask to `and` the byte with. |

**Returns** the byte, or 0 if there is no structure.

**Example**

```freebasic
print "processor family:"; CBiosTable( 4 ).GetUByte( &h06 )
print "chassis type:"; CBiosTable( 3 ).GetUByte( &h05, &h7F )
```

### GetWord

```freebasic
function GetWord( byval offset as long ) as WORD
```

Returns the 16-bit field at `offset`.

| Parameter | Meaning |
| --- | --- |
| `offset` | The offset of the field. |

**Returns** the value, or 0 if there is no structure.

**Example**

```freebasic
print "current speed:"; CBiosTable( 4 ).GetWord( &h16 ); " MHz"
```

### GetDWord

```freebasic
function GetDWord( byval offset as long ) as DWORD
```

Returns the 32-bit field at `offset`.

| Parameter | Meaning |
| --- | --- |
| `offset` | The offset of the field. |

**Returns** the value, or 0 if there is no structure.

**Example**

```freebasic
' memory device, SMBIOS 2.7+: the extended size in MB, when the size field at &h0C is &h7FFF
dim mem as CBiosTable = 17
if mem.GetWord( &h0C ) = &h7FFF then print mem.GetDWord( &h1C ); " MB"
```

### GetQWord

```freebasic
function GetQWord( byval offset as long ) as ulongint
```

Returns the 64-bit field at `offset`, read as eight bytes, lowest first.

| Parameter | Meaning |
| --- | --- |
| `offset` | The offset of the field. |

**Returns** the value, or 0 if there is no structure.

**Example**

```freebasic
print "processor id: "; hex( CBiosTable( 4 ).GetQWord( &h08 ), 16 )
```

## See also

- [Firmware functions](SysWin-Dmi-Firmware): the BIOS fields as functions, and the structures
- [SMBIOS specification](https://www.dmtf.org/standards/smbios) (DMTF)
