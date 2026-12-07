[Home](Home) › [All Categories](Categories) › [sys/win](Category-Sys-Win) › **sys/win/dmi**

# sys/win/dmi

Reads the computer's firmware tables and asks its disks about themselves.

DMI, the Desktop Management Interface, is how a PC describes its own hardware. The firmware
keeps the description as **SMBIOS** tables: one structure for the BIOS, one for the system, one
for the motherboard, the chassis, each processor and each memory slot, holding names, serial
numbers, speeds and flags. Windows hands a copy of the tables to any program, without
administrator rights, through `GetSystemFirmwareTable`. The module also talks to disk drivers
directly with `DeviceIoControl`, for the geometry, size, model and serial number of a disk.

The module has three parts:

- **[CBiosTable](CBiosTable)**, a class that loads the SMBIOS tables, finds the structure of
  one type and reads its strings and numbers by offset.
- **[Firmware functions](SysWin-Dmi-Firmware)**: one field each of the BIOS, the system, the
  motherboard, the chassis, the first processor and the first memory slot, and the structures that
  describe the tables.
- **[Disk functions](SysWin-Dmi-Disks)**: a disk's size, geometry, media type, model, serial
  number, sector alignment and adapter, and the disk a volume such as `C:` is on.

**Errors.** The firmware functions return an empty string or 0 when the firmware does not
supply a value. The disk functions return a tuple, the value and a Windows error code that is 0
on success; [GetWinErrMsg](SysWin-Program-Basics#getwinerrmsg) turns the code into text.

`sys/win/dmi` is the work of José Roca.

## Importing

```freebasic
#import "sys/win"
#import "sys/win/dmi"
using win, dmi
```

`sys/win/dmi` does not import `sys/win` itself; import it too for
[GetWinErrMsg](SysWin-Program-Basics#getwinerrmsg) and the other helpers. The module brings in
`windows.bi` and `win/winioctl.bi`, so `DISK_GEOMETRY_EX`, `STORAGE_DEVICE_DESCRIPTOR`,
`MEDIA_TYPE` and the `IOCTL_*` codes are there in any file that imports it.

## Example

A console program that describes the machine it runs on:

```freebasic
#import "sys/win"
#import "sys/win/dmi"
using win, dmi

function main() as long
    print "BIOS:   "; GetBiosVendor(); " "; GetBiosVersion(); ", "; GetBiosReleaseDate()
    print "System: "; GetSystemManufacturer(); " "; GetSystemProductName()
    print "Board:  "; GetBaseBoardManufacturer(); " "; GetBaseBoardProduct()
    print "CPU:    "; trim( GetProcessorVersion() ); ","; GetProcessorCoreCount() and &hFF; " cores"
    print "UUID:   "; GetSystemUUID()

    var (nSize, dwErr) = GetDiskSize( "//./PhysicalDrive0" )
    if dwErr then
        print "Disk 0: "; GetWinErrMsg( dwErr )
    else
        print "Disk 0:"; nSize \ 1000000000; " GB, serial "; GetStorageDeviceSerialNumber( "//./PhysicalDrive0" )._1
    end if
    print "C: is on PhysicalDrive"; GetVolumeDiskNumber( "//./C:" )
    return 0
end function

end main()
```

On one desktop it prints (its serial number and UUID replaced here):

```text
BIOS:   American Megatrends Inc. 2214, 01/02/2024
System: ASUS System Product Name
Board:  ASUSTeK COMPUTER INC. ROG STRIX B650-A GAMING WIFI
CPU:    AMD Ryzen 9 7950X3D 16-Core Processor, 16 cores
UUID:   12345678-9ABC-DEF0-0123-456789ABCDEF
Disk 0: 2048 GB, serial 1234567890123
C: is on PhysicalDrive 1
```

What the firmware fills in is up to the maker: "System Product Name" above is the placeholder
a board maker left in. A virtual machine reports the hypervisor's values.

## Pages

| Page | What it does |
| --- | --- |
| [CBiosTable](CBiosTable) | Loads the SMBIOS firmware tables and reads the strings and numbers of one structure. |
| [Firmware functions](SysWin-Dmi-Firmware) | Returns the BIOS, system, board, chassis, processor and memory fields of the firmware. |
| [Disk functions](SysWin-Dmi-Disks) | Returns a disk's size, geometry, model, serial number, alignment and adapter. |

## See also

- [Hardware](Category-Hardware): `std/hardware`, the machine, its firmware, CPU and disks on
  Windows, Linux and macOS alike
- [Windows version and system](SysWin-Windows-Version): the Windows version, edition and
  bitness, and a network adapter's address
- [SMBIOS specification](https://www.dmtf.org/standards/smbios) (DMTF): every structure type
  and the offset of every field
