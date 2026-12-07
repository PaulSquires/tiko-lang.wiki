[Home](Home) › [All Categories](Categories) › [sys/win](Category-Sys-Win) › [sys/win/dmi](SysWin-Dmi) › **Firmware functions**

# Firmware functions

Returns the BIOS, system, board, chassis, processor and memory fields of the firmware.

These functions read single fields of the SMBIOS tables through a [CBiosTable](CBiosTable) of
their own, so each call copies the table once. Each reads the **first** structure of its type:
on a machine with two processors the processor functions describe the first, and the memory
functions describe the first memory slot, filled or not. [CBiosTable](CBiosTable) reaches the
others.

What the firmware fills in is up to the maker. Fields a board maker left alone hold placeholders
such as `To be filled by O.E.M.` or `Default string`, and many strings are padded with spaces:
`trim` them before comparing. The structures at the end of the page describe
the table as Windows returns it and the first fields of the BIOS and system structures.

## Importing

```freebasic
#import "sys/win"
#import "sys/win/dmi"
using win, dmi
```

## Example

Describes the BIOS, including its ROM size and some of its characteristics:

```freebasic
#import "sys/win"
#import "sys/win/dmi"
using win, dmi

print GetBiosVendor(); " "; GetBiosVersion(); ", released "; GetBiosReleaseDate()

dim nRom as int32 = GetBiosROMSize()
if nRom = &hFF then
    ' too big for the old field: the size is in the SMBIOS 3.1 field at 18h
    dim nExtSize as uint32 = CBiosTable( 0 ).GetWord( &h18 )
    print "ROM:"; nExtSize and &h3FFF; iif( ( nExtSize shr 14 ) = 1, " GB", " MB" )
else
    print "ROM:"; ( nRom + 1 ) * 64; " KB"
end if

dim nFlags as uint64 = CBiosTable( 0 ).GetQWord( &h0A )
if nFlags and &h800 then print "the BIOS can be upgraded"
if nFlags and &h8000 then print "it can boot from a CD"
dim nExtBits as int32 = GetBiosCharacteristicsExt2()
if nExtBits and &h08 then print "UEFI is supported"
if nExtBits and &h10 then print "this is a virtual machine"
print "system UUID "; dmi.GetSystemUUID()
```

On one desktop it prints (its UUID replaced here):

```text
American Megatrends Inc. 2214, released 01/02/2024
ROM: 32 MB
the BIOS can be upgraded
it can boot from a CD
UEFI is supported
system UUID 12345678-9ABC-DEF0-0123-456789ABCDEF
```

## Functions

| Function | Does |
| --- | --- |
| **BIOS**, type 0 | |
| [GetBiosVendor](#getbiosvendor) | Returns the name of the BIOS vendor. |
| [GetBiosVersion](#getbiosversion) | Returns the BIOS version. |
| [GetBiosReleaseDate](#getbiosreleasedate) | Returns the BIOS release date, as `mm/dd/yyyy`. |
| [GetBiosROMSize](#getbiosromsize) | Returns the BIOS ROM size field. |
| [GetBiosCharacteristicsExt1](#getbioscharacteristicsext1) | Returns the first characteristics extension byte: ACPI, USB legacy, AGP… |
| [GetBiosCharacteristicsExt2](#getbioscharacteristicsext2) | Returns the second characteristics extension byte: UEFI, virtual machine… |
| **System**, type 1 | |
| [GetSystemManufacturer](#getsystemmanufacturer) | Returns the maker of the computer. |
| [GetSystemProductName](#getsystemproductname) | Returns the computer's product name. |
| [GetSystemVersion](#getsystemversion) | Returns the computer's version. |
| [GetSystemSerialNumber](#getsystemserialnumber) | Returns the computer's serial number. |
| [GetSystemUUID](#getsystemuuid) | Returns the system UUID as text. |
| [GetWakeupType](#getwakeuptype) | Returns what turned the computer on. |
| [GetSystemSKUNumber](#getsystemskunumber) | Returns the computer's SKU number. |
| [GetSystemFamily](#getsystemfamily) | Returns the product family the computer belongs to. |
| **Motherboard**, type 2 | |
| [GetBaseBoardManufacturer](#getbaseboardmanufacturer) | Returns the maker of the motherboard. |
| [GetBaseBoardProduct](#getbaseboardproduct) | Returns the motherboard's model. |
| [GetBaseBoardVersion](#getbaseboardversion) | Returns the motherboard's version. |
| [GetBaseBoardSerialNumber](#getbaseboardserialnumber) | Returns the motherboard's serial number. |
| [GetBaseBoardAssetTag](#getbaseboardassettag) | Returns the motherboard's asset tag. |
| **Chassis**, type 3 | |
| [GetChassisManufacturer](#getchassismanufacturer) | Returns the maker of the case. |
| [GetChassisType](#getchassistype) | Returns the kind of case: desktop, tower, laptop… |
| [GetChassisLockPresent](#getchassislockpresent) | Tells whether the case has a lock. |
| [GetChassisVersion](#getchassisversion) | Returns the case's version. |
| [GetChassisSerialNumber](#getchassisserialnumber) | Returns the case's serial number. |
| [GetChassisAssetTag](#getchassisassettag) | Returns the case's asset tag. |
| **Processor**, type 4 | |
| [GetProcessorSocket](#getprocessorsocket) | Returns the label of the processor's socket. |
| [GetProcessorType](#getprocessortype) | Returns the kind of processor: central, math, DSP, video. |
| [GetProcessorFamily](#getprocessorfamily) | Returns the processor family code. |
| [GetProcessorManufacturer](#getprocessormanufacturer) | Returns the maker of the processor. |
| [GetProcessorID](#getprocessorid) | Returns the processor's `CPUID` signature and feature flags. |
| [GetProcessorVersion](#getprocessorversion) | Returns the processor's name. |
| [GetProcessorExternalClock](#getprocessorexternalclock) | Returns the external clock, in MHz. |
| [GetProcessorMaxSpeed](#getprocessormaxspeed) | Returns the highest speed the system supports, in MHz. |
| [GetProcessorCurrentSpeed](#getprocessorcurrentspeed) | Returns the speed at boot, in MHz. |
| [GetProcessorSerialNumber](#getprocessorserialnumber) | Returns the processor's serial number. |
| [GetProcessorAssetTag](#getprocessorassettag) | Returns the processor's asset tag. |
| [GetProcessorPartNumber](#getprocessorpartnumber) | Returns the processor's part number. |
| [GetProcessorCoreCount](#getprocessorcorecount) | Returns the number of cores. |
| [GetProcessorThreadCount](#getprocessorthreadcount) | Returns the number of threads. |
| **Memory device**, type 17 | |
| [GetMemoryDeviceLocator](#getmemorydevicelocator) | Returns the label of the first memory slot. |
| [GetMemoryDeviceBankLocator](#getmemorydevicebanklocator) | Returns the bank of the first memory slot. |
| [GetMemoryDeviceManufacturer](#getmemorydevicemanufacturer) | Returns the maker of the module in the first slot. |
| [GetMemoryDeviceSerialNumber](#getmemorydeviceserialnumber) | Returns the module's serial number. |
| [GetMemoryDeviceAssetTag](#getmemorydeviceassettag) | Returns the module's asset tag. |
| [GetMemoryDevicePartNumber](#getmemorydevicepartnumber) | Returns the module's part number. |

## Types

| Type | Holds |
| --- | --- |
| [RawSMBIOSData](#rawsmbiosdata) | The SMBIOS table as `GetSystemFirmwareTable` returns it. |
| [RawSMBIOSTable](#rawsmbiostable) | The header every SMBIOS structure starts with. |
| [RawSMBIOSBiosInfo](#rawsmbiosbiosinfo) | The formatted area of the BIOS structure, type 0. |
| [RawSMBIOSSystemInfo](#rawsmbiossysteminfo) | The formatted area of the system structure, type 1. |

## Reference

### GetBiosVendor

```freebasic
function GetBiosVendor() as string
```

Returns the name of the company that made the BIOS (type 0, offset `&h04`), such as
`American Megatrends Inc.`.

**Returns** the name, or "" if the firmware does not give one.

**Example**

```freebasic
print "BIOS by "; GetBiosVendor()
```

### GetBiosVersion

```freebasic
function GetBiosVersion() as string
```

Returns the BIOS version (type 0, offset `&h05`), in whatever form the vendor writes it.

**Returns** the version, or "".

**Example**

```freebasic
print "BIOS version "; GetBiosVersion()
```

### GetBiosReleaseDate

```freebasic
function GetBiosReleaseDate() as string
```

Returns the release date of the BIOS (type 0, offset `&h08`). The specification asks for
`mm/dd/yyyy`; firmware from before SMBIOS 2.3 may write `mm/dd/yy`.

**Returns** the date, or "".

**Example**

```freebasic
print "released "; GetBiosReleaseDate()
```

### GetBiosROMSize

```freebasic
function GetBiosROMSize() as ubyte
```

Returns the ROM size field of the BIOS structure (type 0, offset `&h09`): the size is
(n + 1) × 64 KB. A ROM of 16 MB or more does not fit; then the field is `&hFF` and the size is
in the extended field at `&h18` (SMBIOS 3.1), as the [example](#example) reads it.

**Returns** the field, 0 to 255, or 0 if there is no BIOS structure.

**Example**

```freebasic
dim n as int32 = GetBiosROMSize()
if n <> &hFF then print "ROM:"; ( n + 1 ) * 64; " KB"
```

### GetBiosCharacteristicsExt1

```freebasic
function GetBiosCharacteristicsExt1() as byte
```

Returns the first BIOS characteristics extension byte (type 0, offset `&h12`, SMBIOS 2.4):
ACPI, USB legacy, AGP, I2O, LS-120, ATAPI ZIP and 1394 boot, and a smart battery. The bits are
listed under [BIOS characteristics](#bios-characteristics).

The result is a signed `byte`, so with bit 7 (smart battery) set it is negative; testing a bit
with `and` works all the same.

**Returns** the byte, or 0 if there is no BIOS structure.

**Example**

```freebasic
if GetBiosCharacteristicsExt1() and &h01 then print "ACPI is supported"
```

### GetBiosCharacteristicsExt2

```freebasic
function GetBiosCharacteristicsExt2() as byte
```

Returns the second BIOS characteristics extension byte (type 0, offset `&h13`, SMBIOS 2.4):
the BIOS Boot Specification, network boot by function key, targeted content distribution, UEFI,
and whether the tables describe a virtual machine. The bits are listed under
[BIOS characteristics](#bios-characteristics).

**Returns** the byte, or 0 if there is no BIOS structure.

**Example**

```freebasic
if GetBiosCharacteristicsExt2() and &h10 then print "running in a virtual machine"
```

### GetSystemManufacturer

```freebasic
function GetSystemManufacturer() as string
```

Returns the name of the company that made the computer (type 1, offset `&h04`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "made by "; GetSystemManufacturer()
```

### GetSystemProductName

```freebasic
function GetSystemProductName() as string
```

Returns the computer's product name, its model (type 1, offset `&h05`). A computer built from parts reports what the motherboard maker put there,
often the placeholder `System Product Name`; [GetBaseBoardProduct](#getbaseboardproduct) is then
the better name.

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "model: "; GetSystemProductName()
```

### GetSystemVersion

```freebasic
function GetSystemVersion() as string
```

Returns the computer's version, in the maker's own form (type 1, offset `&h06`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "version: "; GetSystemVersion()
```

### GetSystemSerialNumber

```freebasic
function GetSystemSerialNumber() as string
```

Returns the computer's serial number, the one on its label (type 1, offset `&h07`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "serial number: "; trim( GetSystemSerialNumber() )
```

### GetSystemUUID

```freebasic
function GetSystemUUID() as string
```

Returns the 16-byte UUID of the system structure (type 1, offset `&h08`) as 32 hexadecimal
digits in five groups, `78563412-BC9A-F0DE-0123-456789ABCDEF`.

Since SMBIOS 2.6 the first three groups are stored lowest byte first, and Windows (`Win32_ComputerSystemProduct.UUID`, `wmic csproduct`) reverses them for display.

**Returns** the UUID, or "" if there is no system structure.

**Example**

```freebasic
print "machine id: "; dmi.GetSystemUUID()
```

### GetWakeupType

```freebasic
function GetWakeupType() as byte
```

Returns what turned the computer on, as the firmware recorded it (type 1, offset `&h18`,
SMBIOS 2.1):

| Value | Means |
| --- | --- |
| 1 | Other |
| 2 | Unknown |
| 3 | APM timer |
| 4 | Modem ring |
| 5 | LAN remote (wake-on-LAN) |
| 6 | Power switch |
| 7 | PCI PME# |
| 8 | AC power restored |

**Returns** the value, or 0 if there is no system structure.

**Example**

```freebasic
if GetWakeupType() = 5 then print "woken over the network"
```

### GetSystemSKUNumber

```freebasic
function GetSystemSKUNumber() as string
```

Returns the computer's SKU number, the maker's code for this configuration (type 1, offset `&h19`) (SMBIOS 2.4).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "SKU: "; GetSystemSKUNumber()
```

### GetSystemFamily

```freebasic
function GetSystemFamily() as string
```

Returns the product family the computer belongs to, such as a laptop line (type 1, offset `&h1A`) (SMBIOS 2.4).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "family: "; GetSystemFamily()
```

### GetBaseBoardManufacturer

```freebasic
function GetBaseBoardManufacturer() as string
```

Returns the name of the company that made the motherboard (type 2, offset `&h04`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "board by "; GetBaseBoardManufacturer()
```

### GetBaseBoardProduct

```freebasic
function GetBaseBoardProduct() as string
```

Returns the motherboard's model, such as `ROG STRIX B650-A GAMING WIFI` (type 2, offset `&h05`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "board: "; GetBaseBoardManufacturer(); " "; GetBaseBoardProduct()
```

### GetBaseBoardVersion

```freebasic
function GetBaseBoardVersion() as string
```

Returns the motherboard's version or revision, such as `Rev 1.xx` (type 2, offset `&h06`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "revision: "; GetBaseBoardVersion()
```

### GetBaseBoardSerialNumber

```freebasic
function GetBaseBoardSerialNumber() as string
```

Returns the motherboard's serial number (type 2, offset `&h07`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "board serial: "; trim( GetBaseBoardSerialNumber() )
```

### GetBaseBoardAssetTag

```freebasic
function GetBaseBoardAssetTag() as string
```

Returns the motherboard's asset tag, the number an organisation tracks it by (type 2, offset `&h08`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "asset tag: "; GetBaseBoardAssetTag()
```

### GetChassisManufacturer

```freebasic
function GetChassisManufacturer() as string
```

Returns the name of the company that made the case (type 3, offset `&h04`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "case by "; GetChassisManufacturer()
```

### GetChassisType

```freebasic
function GetChassisType() as byte
```

Returns the kind of case (type 3, offset `&h05`, bits 0–6):

| Value | Case | Value | Case |
| --- | --- | --- | --- |
| 1 | Other | 19 | Sub-chassis |
| 2 | Unknown | 20 | Bus expansion chassis |
| 3 | Desktop | 21 | Peripheral chassis |
| 4 | Low-profile desktop | 22 | RAID chassis |
| 5 | Pizza box | 23 | Rack mount chassis |
| 6 | Mini tower | 24 | Sealed-case PC |
| 7 | Tower | 25 | Multi-system chassis |
| 8 | Portable | 26 | CompactPCI |
| 9 | Laptop | 27 | AdvancedTCA |
| 10 | Notebook | 28 | Blade |
| 11 | Hand-held | 29 | Blade enclosure |
| 12 | Docking station | 30 | Tablet |
| 13 | All-in-one | 31 | Convertible |
| 14 | Sub-notebook | 32 | Detachable |
| 15 | Space-saving | 33 | IoT gateway |
| 16 | Lunch box | 34 | Embedded PC |
| 17 | Main server chassis | 35 | Mini PC |
| 18 | Expansion chassis | 36 | Stick PC |

**Returns** the value, or 0 if there is no chassis structure.

**Example**

```freebasic
select case GetChassisType()
case 8 to 10, 14, 30 to 32 : print "a portable computer"
case else                  : print "a stationary computer"
end select
```

### GetChassisLockPresent

```freebasic
function GetChassisLockPresent() as byte
```

Tells whether the case has a lock (type 3, offset `&h05`, bit 7). The bit comes back in place,
as a signed `byte`: −128 when there is a lock. Test it against 0.

**Returns** −128 when the case has a lock, 0 when it has none or there is no chassis structure.

**Example**

```freebasic
if GetChassisLockPresent() <> 0 then print "the case has a lock"
```

### GetChassisVersion

```freebasic
function GetChassisVersion() as string
```

Returns the case's version (type 3, offset `&h06`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "case version: "; GetChassisVersion()
```

### GetChassisSerialNumber

```freebasic
function GetChassisSerialNumber() as string
```

Returns the case's serial number (type 3, offset `&h07`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "case serial: "; trim( GetChassisSerialNumber() )
```

### GetChassisAssetTag

```freebasic
function GetChassisAssetTag() as string
```

Returns the case's asset tag (type 3, offset `&h08`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "case asset tag: "; GetChassisAssetTag()
```

### GetProcessorSocket

```freebasic
function GetProcessorSocket() as string
```

Returns the label of the processor's socket on the board, such as `AM5` or `LGA1700` (type 4, offset `&h04`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "socket: "; GetProcessorSocket()
```

### GetProcessorType

```freebasic
function GetProcessorType() as byte
```

Returns the kind of processor (type 4, offset `&h05`):

| Value | Means |
| --- | --- |
| 1 | Other |
| 2 | Unknown |
| 3 | Central processor |
| 4 | Math processor |
| 5 | DSP processor |
| 6 | Video processor |

**Returns** the value, or 0 if there is no processor structure.

**Example**

```freebasic
if GetProcessorType() = 3 then print "a CPU"
```

### GetProcessorFamily

```freebasic
function GetProcessorFamily() as ubyte
```

Returns the processor family code (type 4, offset `&h06`), from the table in the SMBIOS
specification. `&hFE` means the code does not fit in a byte: the family is then the word at
`&h28` (SMBIOS 2.6), read with [GetWord](CBiosTable#getword).

**Returns** the code, or 0 if there is no processor structure.

**Example**

```freebasic
dim nFamily as int32 = GetProcessorFamily()
if nFamily = &hFE then nFamily = CBiosTable( 4 ).GetWord( &h28 )
print "family code &h"; hex( nFamily )
```

### GetProcessorManufacturer

```freebasic
function GetProcessorManufacturer() as string
```

Returns the name of the company that made the processor, such as
`Advanced Micro Devices, Inc.` (type 4, offset `&h07`).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "CPU by "; GetProcessorManufacturer()
```

### GetProcessorID

```freebasic
function GetProcessorID() as ulongint
```

Returns the 8-byte processor ID (type 4, offset `&h08`). On an x86 processor the low
32 bits are the signature `CPUID` leaf 1 returns in `EAX` (stepping, model, family) and the
high 32 bits its feature flags from `EDX`.

**Returns** the ID, or 0 if there is no processor structure.

**Example**

```freebasic
dim nId as ulongint = GetProcessorID()
print "signature &h"; hex( nId and &hFFFFFFFF ); ", features &h"; hex( nId shr 32 )
```

### GetProcessorVersion

```freebasic
function GetProcessorVersion() as string
```

Returns the processor's name, such as
`AMD Ryzen 9 7950X3D 16-Core Processor` (type 4, offset `&h10`). The name is often padded with spaces.

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "CPU: "; trim( GetProcessorVersion() )
```

### GetProcessorExternalClock

```freebasic
function GetProcessorExternalClock() as word
```

Returns the external clock, the bus frequency the processor is fed (type 4, offset `&h12`), in MHz.

**Returns** the speed in MHz, or 0 when it is unknown or there is no processor structure.

**Example**

```freebasic
print "bus clock: "; GetProcessorExternalClock(); " MHz"
```

### GetProcessorMaxSpeed

```freebasic
function GetProcessorMaxSpeed() as word
```

Returns the highest speed the system supports for the processor, which may be more than the
processor fitted can reach (type 4, offset `&h14`), in MHz.

**Returns** the speed in MHz, or 0 when it is unknown or there is no processor structure.

**Example**

```freebasic
print "up to "; GetProcessorMaxSpeed(); " MHz"
```

### GetProcessorCurrentSpeed

```freebasic
function GetProcessorCurrentSpeed() as word
```

Returns the processor's speed when the computer started, not its speed now (type 4, offset `&h16`), in MHz.

**Returns** the speed in MHz, or 0 when it is unknown or there is no processor structure.

**Example**

```freebasic
print "started at "; GetProcessorCurrentSpeed(); " MHz"
```

### GetProcessorSerialNumber

```freebasic
function GetProcessorSerialNumber() as string
```

Returns the processor's serial number (type 4, offset `&h20`) (SMBIOS 2.3). Desktop processors seldom have one; the field then says `Unknown` or is empty.

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "CPU serial: "; GetProcessorSerialNumber()
```

### GetProcessorAssetTag

```freebasic
function GetProcessorAssetTag() as string
```

Returns the processor's asset tag (type 4, offset `&h21`) (SMBIOS 2.3).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "CPU asset tag: "; GetProcessorAssetTag()
```

### GetProcessorPartNumber

```freebasic
function GetProcessorPartNumber() as string
```

Returns the processor's part number (type 4, offset `&h22`) (SMBIOS 2.3).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "CPU part: "; trim( GetProcessorPartNumber() )
```

### GetProcessorCoreCount

```freebasic
function GetProcessorCoreCount() as byte
```

Returns the number of cores in the processor (type 4, offset `&h23`, SMBIOS 2.5). The field is not checked
against the structure's length, so on firmware older than 2.5 it reads whatever follows.

The result is a signed `byte`: `and` it with `&hFF`. `&hFF` means 255 or more, and the count
is then the word at `&h2A` (SMBIOS 3.0), read with [GetWord](CBiosTable#getword).

**Returns** the count, 0 when it is unknown or there is no processor structure.

**Example**

```freebasic
print GetProcessorCoreCount() and &hFF; " cores"
```

### GetProcessorThreadCount

```freebasic
function GetProcessorThreadCount() as byte
```

Returns the number of threads the processor runs at once (type 4, offset `&h25`, SMBIOS 2.5). The field is not checked
against the structure's length, so on firmware older than 2.5 it reads whatever follows.

The result is a signed `byte`: `and` it with `&hFF`. `&hFF` means 255 or more, and the count
is then the word at `&h2E` (SMBIOS 3.0), read with [GetWord](CBiosTable#getword).

**Returns** the count, 0 when it is unknown or there is no processor structure.

**Example**

```freebasic
print GetProcessorThreadCount() and &hFF; " threads"
```

### GetMemoryDeviceLocator

```freebasic
function GetMemoryDeviceLocator() as string
```

Returns the label of the first memory slot, as printed on the board or in the
manual, such as `DIMM 0` (type 17, offset `&h10`) (SMBIOS 2.1).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "slot: "; GetMemoryDeviceLocator()
```

### GetMemoryDeviceBankLocator

```freebasic
function GetMemoryDeviceBankLocator() as string
```

Returns the bank or channel of the first memory slot, such as `P0 CHANNEL A` (type 17, offset `&h11`) (SMBIOS 2.1).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "bank: "; GetMemoryDeviceBankLocator()
```

### GetMemoryDeviceManufacturer

```freebasic
function GetMemoryDeviceManufacturer() as string
```

Returns the maker of the module in the first slot (type 17, offset `&h17`) (SMBIOS 2.3). An empty slot gives "" or a placeholder.

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "memory by "; GetMemoryDeviceManufacturer()
```

### GetMemoryDeviceSerialNumber

```freebasic
function GetMemoryDeviceSerialNumber() as string
```

Returns the serial number of the module in the first slot (type 17, offset `&h18`) (SMBIOS 2.3).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "module serial: "; GetMemoryDeviceSerialNumber()
```

### GetMemoryDeviceAssetTag

```freebasic
function GetMemoryDeviceAssetTag() as string
```

Returns the asset tag of the module in the first slot (type 17, offset `&h19`) (SMBIOS 2.3).

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "module asset tag: "; GetMemoryDeviceAssetTag()
```

### GetMemoryDevicePartNumber

```freebasic
function GetMemoryDevicePartNumber() as string
```

Returns the part number of the module in the first slot, such as
`F5-6400J3239G16G` (type 17, offset `&h1A`) (SMBIOS 2.3). The part number is often padded with spaces.

**Returns** the text, or "" if the firmware does not give it.

**Example**

```freebasic
print "module: "; trim( GetMemoryDevicePartNumber() )
```

### BIOS characteristics

The bits of the 64-bit field at type 0, offset `&h0A` ([GetQWord](CBiosTable#getqword)):

| Bit | Value | Means |
| --- | --- | --- |
| 3 | `&h8` | The characteristics are not supported (and the other bits mean nothing). |
| 4 | `&h10` | ISA |
| 5 | `&h20` | MCA |
| 6 | `&h40` | EISA |
| 7 | `&h80` | PCI |
| 8 | `&h100` | PC Card (PCMCIA) |
| 9 | `&h200` | Plug and Play |
| 10 | `&h400` | APM |
| 11 | `&h800` | The BIOS can be upgraded (flash). |
| 12 | `&h1000` | BIOS shadowing is allowed. |
| 13 | `&h2000` | VL-VESA |
| 14 | `&h4000` | ESCD |
| 15 | `&h8000` | Boot from CD |
| 16 | `&h10000` | Selectable boot |
| 17 | `&h20000` | The BIOS ROM is socketed. |
| 18 | `&h40000` | Boot from PC Card |
| 19 | `&h80000` | Enhanced Disk Drive (EDD) |

The two extension bytes, [GetBiosCharacteristicsExt1](#getbioscharacteristicsext1) (`&h12`) and
[GetBiosCharacteristicsExt2](#getbioscharacteristicsext2) (`&h13`), SMBIOS 2.4:

| Byte | Value | Means |
| --- | --- | --- |
| `&h12` | `&h01` | ACPI |
| `&h12` | `&h02` | USB legacy |
| `&h12` | `&h04` | AGP |
| `&h12` | `&h08` | I2O boot |
| `&h12` | `&h10` | LS-120 boot |
| `&h12` | `&h20` | ATAPI ZIP drive boot |
| `&h12` | `&h40` | 1394 boot |
| `&h12` | `&h80` | Smart battery |
| `&h13` | `&h01` | BIOS Boot Specification |
| `&h13` | `&h02` | Function key–initiated network boot |
| `&h13` | `&h04` | Targeted content distribution |
| `&h13` | `&h08` | UEFI |
| `&h13` | `&h10` | The table describes a virtual machine. |

### RawSMBIOSData

```freebasic
type RawSMBIOSData
    Used20CallingMethod as BYTE
    SMBIOSMajorVersion as BYTE
    SMBIOSMinorVersion as BYTE
    DmiRevision as BYTE
    Length as DWORD
    SMBIOSTableData(0) as BYTE
end type
```

The buffer `GetSystemFirmwareTable` fills for the `RSMB` provider: the SMBIOS version, then
`Length` bytes of structures starting at `SMBIOSTableData`. [CBiosTable](CBiosTable) walks it.

Microsoft Learn: [GetSystemFirmwareTable](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-getsystemfirmwaretable)

### RawSMBIOSTable

```freebasic
type RawSMBIOSTable
    as BYTE Type
    as BYTE Length
    as WORD Handle
end type
```

The four bytes every SMBIOS structure starts with: its type, the length of its formatted area
(the strings follow it), and a handle other structures use to refer to it.
[GetTable](CBiosTable#gettable) returns a pointer to one.

### RawSMBIOSBiosInfo

```freebasic
type RawSMBIOSBiosInfo field = 1
    as RawSMBIOSTable Header
    as BYTE Vendor                 ' 04h, string number
    as BYTE Version                ' 05h, string number
    as WORD StartingAddrSeg        ' 06h
    as BYTE ReleaseDate            ' 08h, string number
    as BYTE ROMSize                ' 09h
    as ULONG64 Characteristics     ' 0Ah
    as BYTE Extension(1)           ' 12h, SMBIOS 2.4
    as BYTE MajorRelease           ' 14h
    as BYTE MinorRelease           ' 15h
    as BYTE ECFirmwareMajor        ' 16h
    as BYTE ECFirmwareMinor        ' 17h
    as WORD EFROMSize              ' 18h, SMBIOS 3.1
end type
```

The formatted area of the BIOS structure, type 0, laid over [GetTable](CBiosTable#gettable)'s
pointer. The string fields hold string numbers, not text. Fields past `Header.Length` are not
there on older firmware.

**Example**

```freebasic
dim bios as CBiosTable = 0
dim p as RawSMBIOSBiosInfo ptr = cast( RawSMBIOSBiosInfo ptr, bios.GetTable() )
if p andalso p->Header.Length > &h15 then print "BIOS release"; p->MajorRelease; "."; p->MinorRelease
```

### RawSMBIOSSystemInfo

```freebasic
type RawSMBIOSSystemInfo
    as RawSMBIOSTable Header
    as BYTE Manufacturer           ' 04h, string number
    as BYTE ProductName            ' 05h, string number
    as BYTE Version                ' 06h, string number
    as BYTE SerialNumber           ' 07h, string number
    as BYTE UUID(15)               ' 08h, SMBIOS 2.1
    as BYTE Wakeup_Type            ' 18h
    as BYTE SKUNumber              ' 19h, string number, SMBIOS 2.4
    as BYTE Family                 ' 1Ah, string number
end type
```

The formatted area of the system structure, type 1.

## See also

- [CBiosTable](CBiosTable): any field of any structure, and the table of common offsets
- [Disk functions](SysWin-Dmi-Disks)
