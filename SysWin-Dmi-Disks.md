[Home](Home) › [All Categories](Categories) › [sys/win](Category-Sys-Win) › [sys/win/dmi](SysWin-Dmi) › **Disk functions**

# Disk functions

Returns a disk's size, geometry, model, serial number, alignment and adapter.

The functions open a device by its path and send its driver an I/O control code with
`DeviceIoControl`. They open it for no access, only to ask, so they need no administrator rights
and do not lock or touch the disk.

**Paths.** A device path is written with forward or backward slashes:

| Path | Opens |
| --- | --- |
| `//./PhysicalDrive0`, `//./PhysicalDrive1` … | A whole disk, by the number Windows gave it. The default of every function that has one. |
| `//./C:` | A volume, by its drive letter: no trailing slash. |

Disk numbers are not drive letters and need not follow them: `C:` is often not on disk 0.
[GetVolumeDiskNumber](#getvolumedisknumber) finds the disk of a volume.

**Results.** Except [GetVolumeDiskNumber](#getvolumedisknumber) and
[GetStorageDeviceDescriptorString](#getstoragedevicedescriptorstring), each function returns a tuple:
the value and a Windows error code, 0 on success. On failure the value is 0 or "" (−1 for
[GetStorageAdapterSrbType](#getstorageadaptersrbtype)):

```freebasic
var (nSize, dwErr) = GetDiskSize( "//./PhysicalDrive0" )
if dwErr then print GetWinErrMsg( dwErr ) else print nSize; " bytes"
```

`ERROR_FILE_NOT_FOUND` (2) means there is no such device. Take a single value by its position
when the error does not matter: `GetDiskSize()._1`.

Each call opens and closes the device again; the geometry functions each read the whole
`DISK_GEOMETRY_EX`.

## Importing

```freebasic
#import "sys/win"
#import "sys/win/dmi"
using win, dmi
```

## Example

Lists every disk with its model, bus, size, sector size and serial number:

```freebasic
#import "sys/win"
#import "sys/win/dmi"
using win, dmi

function main() as long
    for i as int32 = 0 to 15
        dim ustrDrive as ustring = "//./PhysicalDrive" & i
        var (pDesc, dwErr) = GetStorageDeviceDescriptor( ustrDrive )
        if dwErr = ERROR_FILE_NOT_FOUND then continue for   ' no disk with this number
        if dwErr then
            print ustrDrive; ": "; GetWinErrMsg( dwErr )
            continue for
        end if
        print ustrDrive; ": "; trim( GetStorageDeviceDescriptorString( pDesc, pDesc->ProductIdOffset ) ); _
              ", bus type"; pDesc->BusType
        Deallocate( pDesc )

        var (nSize, e1) = GetDiskSize( ustrDrive )
        var (nBps, e2) = GetBytesPerSector( ustrDrive )
        var (nMedia, e3) = GetMediaType( ustrDrive )
        print "    "; nSize \ 1000000000; " GB,"; nBps; " bytes a sector, "; _
              iif( nMedia = FixedMedia, "fixed", "removable" )
        print "    serial "; GetStorageDeviceSerialNumber( ustrDrive )._1
    next
    return 0
end function

end main()
```

On one desktop it prints (its serial numbers replaced here):

```text
//./PhysicalDrive0: P3-2TB, bus type 11
     2048 GB,512 bytes a sector, fixed
    serial 1234567890123
//./PhysicalDrive1: WD_BLACK SN850X 2000GB, bus type 17
     2000 GB,512 bytes a sector, fixed
    serial ABCD_0000_1234_0001_001B_448B_0000_0001.
```

Bus type 11 is SATA and 17 NVMe (`BusTypeSata`, `BusTypeNvme`); 7 is USB. The serial number is
the string the drive reports, punctuation included.

## Functions

| Function | Does |
| --- | --- |
| [GetDiskSize](#getdisksize) | Returns the size of a disk in bytes. |
| [GetBytesPerSector](#getbytespersector) | Returns the number of bytes in a sector. |
| [GetCylinders](#getcylinders) | Returns the number of cylinders. |
| [GetTracksPerCylinder](#gettrackspercylinder) | Returns the number of tracks per cylinder. |
| [GetSectorsPerTrack](#getsectorspertrack) | Returns the number of sectors per track. |
| [GetMediaType](#getmediatype) | Returns the type of media, fixed or removable. |
| [GetStorageDeviceSerialNumber](#getstoragedeviceserialnumber) | Returns the serial number of a disk. |
| [GetStorageDeviceVendorId](#getstoragedevicevendorid) | Returns the vendor of a disk. |
| [GetStorageDeviceProductId](#getstoragedeviceproductid) | Returns the model of a disk. |
| [GetStorageDeviceProductRevision](#getstoragedeviceproductrevision) | Returns the firmware revision of a disk. |
| [GetStorageDeviceBusType](#getstoragedevicebustype) | Returns the bus a disk is on: SATA, NVMe, USB… |
| [GetStorageDeviceDescriptor](#getstoragedevicedescriptor) | Returns the vendor, product, serial and bus of a disk, in one structure. |
| [GetStorageDeviceDescriptorString](#getstoragedevicedescriptorstring) | Returns one of the strings of that structure. |
| [GetStorageAccessBytesPerLogicalSector](#getstorageaccessbytesperlogicalsector) | Returns the size of a sector as the disk is addressed. |
| [GetStorageAccessBytesPerPhysicalSector](#getstorageaccessbytesperphysicalsector) | Returns the size of a sector as the disk writes it. |
| [GetStorageAccessBytesOffsetForSectorAlignment](#getstorageaccessbytesoffsetforsectoralignment) | Returns where the first logical sector starts in the first physical one. |
| [GetStorageAccessBytesPerCacheLine](#getstorageaccessbytespercacheline) | Returns the size of the disk's cache line. |
| [GetStorageAccessBytesOffsetForCacheAlignment](#getstorageaccessbytesoffsetforcachealignment) | Returns the offset that aligns access with the cache. |
| [GetStorageAccessAlignmentDescriptor](#getstorageaccessalignmentdescriptor) | Returns the five alignment values, in one structure. |
| [GetStorageAdapterBusType](#getstorageadapterbustype) | Returns the bus of the adapter a disk is attached through. |
| [GetStorageAdapterBusMajorVersion](#getstorageadapterbusmajorversion) | Returns the major version of the adapter's bus. |
| [GetStorageAdapterBusMinorVersion](#getstorageadapterbusminorversion) | Returns the minor version of the adapter's bus. |
| [GetStorageAdapterMaximumTransferLength](#getstorageadaptermaximumtransferlength) | Returns the most bytes the adapter moves in one transfer. |
| [GetStorageAdapterMaximumPhysicalPages](#getstorageadaptermaximumphysicalpages) | Returns the most memory pages one transfer can gather. |
| [GetStorageAdapterAlignmentMask](#getstorageadapteralignmentmask) | Returns the alignment a transfer buffer needs. |
| [GetStorageAdapterAdapterUsesPio](#getstorageadapteradapterusespio) | Tells whether the adapter uses programmed I/O. |
| [GetStorageAdapterAdapterScansDown](#getstorageadapteradapterscansdown) | Tells whether the adapter scans from its highest device number. |
| [GetStorageAdapterCommandQueueing](#getstorageadaptercommandqueueing) | Tells whether the adapter queues commands. |
| [GetStorageAdapterAcceleratedTransfer](#getstorageadapteracceleratedtransfer) | Tells whether the adapter supports synchronous transfers. |
| [GetStorageAdapterSrbType](#getstorageadaptersrbtype) | Returns the kind of request block the adapter takes. |
| [GetStorageAdapterDescriptor](#getstorageadapterdescriptor) | Returns all the adapter's values, in one structure. |
| [GetVolumeDiskNumber](#getvolumedisknumber) | Returns the number of the disk a volume is on. |

## Reference

### GetDiskSize

```freebasic
function GetDiskSize( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (LONGLONG, DWORD)
```

Returns the size of a disk in bytes, as its driver reports it.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the size and 0, or 0 and the error code.

**Example**

```freebasic
var (nSize, dwErr) = GetDiskSize( "//./PhysicalDrive1" )
if dwErr = 0 then print nSize \ ( 1024 * 1024 * 1024 ); " GiB"
```

Microsoft Learn: [IOCTL_DISK_GET_DRIVE_GEOMETRY_EX](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-ioctl_disk_get_drive_geometry_ex)

### GetBytesPerSector

```freebasic
function GetBytesPerSector( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (DWORD, DWORD)
```

Returns the number of bytes in a sector of the disk: 512 on most disks, 4096 on some.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the sector size and 0, or 0 and the error code.

**Example**

```freebasic
var (bps, errcode) = GetBytesPerSector()
if errcode then print GetWinErrMsg( errcode ) else print "bytes per sector:"; bps
```

### GetCylinders

```freebasic
function GetCylinders( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (LONGLONG, DWORD)
```

Returns the number of cylinders of the disk. Modern disks have no real cylinders; the driver
reports a geometry that multiplies out to about the disk's size, with
[GetTracksPerCylinder](#gettrackspercylinder), [GetSectorsPerTrack](#getsectorspertrack) and
[GetBytesPerSector](#getbytespersector).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the cylinders and 0, or 0 and the error code.

**Example**

```freebasic
print "cylinders:"; GetCylinders()._1
```

### GetTracksPerCylinder

```freebasic
function GetTracksPerCylinder( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (DWORD, DWORD)
```

Returns the number of tracks per cylinder (heads) in the geometry the driver reports.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the tracks and 0, or 0 and the error code.

**Example**

```freebasic
print "tracks per cylinder:"; GetTracksPerCylinder()._1
```

### GetSectorsPerTrack

```freebasic
function GetSectorsPerTrack( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (spt as DWORD, errCode as DWORD)
```

Returns the number of sectors per track in the geometry the driver reports.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the sectors and 0, or 0 and the error code.

**Example**

```freebasic
dim nCapacity as int64 = GetCylinders()._1 * GetTracksPerCylinder()._1 _
                       * GetSectorsPerTrack().spt * GetBytesPerSector()._1
print "geometry capacity:"; nCapacity; " of"; GetDiskSize()._1
```

### GetMediaType

```freebasic
function GetMediaType( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (MEDIA_TYPE, DWORD)
```

Returns the type of media in the drive: `FixedMedia` (12) for a hard disk or SSD,
`RemovableMedia` (11) for other removable media, or one of the floppy formats of the
`MEDIA_TYPE` enumeration.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the media type and 0, or 0 (`Unknown`) and the error code.

**Example**

```freebasic
if GetMediaType( "//./PhysicalDrive1" )._1 = RemovableMedia then print "removable"
```

Microsoft Learn: [MEDIA_TYPE](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ne-winioctl-media_type)

### GetStorageDeviceSerialNumber

```freebasic
function GetStorageDeviceSerialNumber( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (string, DWORD)
```

Returns the serial number the disk reports through `IOCTL_STORAGE_QUERY_PROPERTY`. This is the
hardware's number, not the volume serial number that `dir` shows. On a volume path such as
`//./C:` it is the serial number of the disk the volume is on.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the serial number and 0, or "" and the error code. A device that reports no serial
number gives "" and 0.

**Example**

```freebasic
var (strSerial, dwErr) = GetStorageDeviceSerialNumber( "//./C:" )
if dwErr then print GetWinErrMsg( dwErr ) else print "serial: "; trim( strSerial )
```

Microsoft Learn: [IOCTL_STORAGE_QUERY_PROPERTY](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-ioctl_storage_query_property)

### GetStorageDeviceVendorId

```freebasic
function GetStorageDeviceVendorId( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (string, DWORD)
```

Returns the vendor the disk reports: the `VendorIdOffset` string of the
[device descriptor](#getstoragedevicedescriptor). Many NVMe and SATA disks report none: the result is then "" with no error, and the product
string names the maker. On a volume path such as `//./C:` it
describes the disk the volume is on.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** "" and 0 when the disk reports no such string; "" and the error code on failure.

**Example**

```freebasic
print "vendor: "; trim( GetStorageDeviceVendorId()._1 )
```

Microsoft Learn: [IOCTL_STORAGE_QUERY_PROPERTY](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-ioctl_storage_query_property)

### GetStorageDeviceProductId

```freebasic
function GetStorageDeviceProductId( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (string, DWORD)
```

Returns the disk's model, such as `WD_BLACK SN850X 2000GB`: the `ProductIdOffset` string of the
[device descriptor](#getstoragedevicedescriptor). On a volume path such as `//./C:` it
describes the disk the volume is on.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** "" and 0 when the disk reports no such string; "" and the error code on failure.

**Example**

```freebasic
print "model: "; trim( GetStorageDeviceProductId( "//./C:" )._1 )
```

Microsoft Learn: [IOCTL_STORAGE_QUERY_PROPERTY](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-ioctl_storage_query_property)

### GetStorageDeviceProductRevision

```freebasic
function GetStorageDeviceProductRevision( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (string, DWORD)
```

Returns the disk's firmware revision: the `ProductRevisionOffset` string of the
[device descriptor](#getstoragedevicedescriptor). On a volume path such as `//./C:` it
describes the disk the volume is on.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** "" and 0 when the disk reports no such string; "" and the error code on failure.

**Example**

```freebasic
print "firmware: "; GetStorageDeviceProductRevision()._1
```

Microsoft Learn: [IOCTL_STORAGE_QUERY_PROPERTY](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-ioctl_storage_query_property)

### GetStorageDeviceBusType

```freebasic
function GetStorageDeviceBusType( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (STORAGE_BUS_TYPE, DWORD)
```

Returns the bus the disk is on, the `BusType` of the [device descriptor](#getstoragedevicedescriptor):

| Value | Bus | Value | Bus |
| --- | --- | --- | --- |
| `BusTypeUnknown` (0) | Unknown | `BusTypeSas` (10) | SAS |
| `BusTypeScsi` (1) | SCSI | `BusTypeSata` (11) | SATA |
| `BusTypeAtapi` (2) | ATAPI | `BusTypeSd` (12) | SD card |
| `BusTypeAta` (3) | ATA | `BusTypeMmc` (13) | MMC |
| `BusType1394` (4) | IEEE 1394 | `BusTypeVirtual` (14) | Virtual |
| `BusTypeSsa` (5) | SSA | `BusTypeFileBackedVirtual` (15) | A virtual disk backed by a file (VHD) |
| `BusTypeFibre` (6) | Fibre Channel | `BusTypeSpaces` (16) | Storage Spaces |
| `BusTypeUsb` (7) | USB | `BusTypeNvme` (17) | NVMe |
| `BusTypeRAID` (8) | RAID | `BusTypeSCM` (18) | Storage-class memory |
| `BusTypeiScsi` (9) | iSCSI | `BusTypeUfs` (19) | UFS |

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the bus type and 0, or 0 and the error code.

**Example**

```freebasic
var (nBus, dwErr) = GetStorageDeviceBusType( "//./PhysicalDrive1" )
if dwErr = 0 andalso nBus = BusTypeUsb then print "an external USB disk"
```

Microsoft Learn: [STORAGE_BUS_TYPE](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ne-winioctl-storage_bus_type)

### GetStorageDeviceDescriptor

```freebasic
function GetStorageDeviceDescriptor( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (PSTORAGE_DEVICE_DESCRIPTOR, DWORD)
```

Returns the device's `STORAGE_DEVICE_DESCRIPTOR`: the bus type (`BusType`), whether the media is
removable (`RemovableMedia`), and the offsets of the vendor, product, revision and serial number
strings, which [GetStorageDeviceDescriptorString](#getstoragedevicedescriptorstring) reads.

The structure is allocated for you: free it with `Deallocate` when you are done.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** a pointer to the descriptor and 0, or 0 and the error code.

**Example**

```freebasic
var (pDesc, dwErr) = GetStorageDeviceDescriptor( "//./PhysicalDrive0" )
if dwErr then
    print GetWinErrMsg( dwErr )
else
    print "vendor:   "; GetStorageDeviceDescriptorString( pDesc, pDesc->VendorIdOffset )
    print "product:  "; GetStorageDeviceDescriptorString( pDesc, pDesc->ProductIdOffset )
    print "revision: "; GetStorageDeviceDescriptorString( pDesc, pDesc->ProductRevisionOffset )
    print "bus type:"; pDesc->BusType
    Deallocate( pDesc )
end if
```

Microsoft Learn: [STORAGE_DEVICE_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_device_descriptor)

### GetStorageDeviceDescriptorString

```freebasic
function GetStorageDeviceDescriptorString( byval pdesc as PSTORAGE_DEVICE_DESCRIPTOR, _
    byval offset as DWORD ) as string
```

Returns the string at one of the descriptor's offsets: `VendorIdOffset`, `ProductIdOffset`,
`ProductRevisionOffset` or `SerialNumberOffset`.

| Parameter | Meaning |
| --- | --- |
| `pdesc` | A descriptor from [GetStorageDeviceDescriptor](#getstoragedevicedescriptor). |
| `offset` | One of its offset fields. |

**Returns** the string, or "" when the offset is 0: the device does not report that string. Many
NVMe disks report no vendor string; their product string names the maker.

**Example**

```freebasic
var (pDesc, dwErr) = GetStorageDeviceDescriptor()
if dwErr = 0 then
    print GetStorageDeviceDescriptorString( pDesc, pDesc->SerialNumberOffset )
    Deallocate( pDesc )
end if
```

### GetStorageAccessBytesPerLogicalSector

```freebasic
function GetStorageAccessBytesPerLogicalSector( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (DWORD, DWORD)
```

Returns the size of a logical sector, the unit the disk is addressed in: almost always 512. It is the `BytesPerLogicalSector` of the
[alignment descriptor](#getstorageaccessalignmentdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the value and 0, or 0 and the error code. A device that does not answer the alignment query,
as some USB and virtual disks do not, gives an error code.

**Example**

```freebasic
print GetStorageAccessBytesPerLogicalSector()._1; " bytes a logical sector"
```

Microsoft Learn: [STORAGE_ACCESS_ALIGNMENT_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_access_alignment_descriptor)

### GetStorageAccessBytesPerPhysicalSector

```freebasic
function GetStorageAccessBytesPerPhysicalSector( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (DWORD, DWORD)
```

Returns the size of a physical sector, the unit the disk writes in: 512, or 4096 on an
"Advanced Format" disk that shows 512-byte logical sectors. Writes that are not whole, aligned
physical sectors make the disk read, change and write back a full sector. It is the `BytesPerPhysicalSector` of the
[alignment descriptor](#getstorageaccessalignmentdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the value and 0, or 0 and the error code. A device that does not answer the alignment query,
as some USB and virtual disks do not, gives an error code.

**Example**

```freebasic
var (nLogical, e1) = GetStorageAccessBytesPerLogicalSector( "//./PhysicalDrive1" )
var (nPhysical, e2) = GetStorageAccessBytesPerPhysicalSector( "//./PhysicalDrive1" )
if e1 = 0 andalso e2 = 0 andalso nPhysical > nLogical then print "512e: align writes to "; nPhysical
```

Microsoft Learn: [STORAGE_ACCESS_ALIGNMENT_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_access_alignment_descriptor)

### GetStorageAccessBytesOffsetForSectorAlignment

```freebasic
function GetStorageAccessBytesOffsetForSectorAlignment( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (DWORD, DWORD)
```

Returns how far into the first physical sector the first logical sector starts, in bytes: 0
on any disk made in the last decade. It is the `BytesOffsetForSectorAlignment` of the
[alignment descriptor](#getstorageaccessalignmentdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the value and 0, or 0 and the error code. A device that does not answer the alignment query,
as some USB and virtual disks do not, gives an error code.

**Example**

```freebasic
if GetStorageAccessBytesOffsetForSectorAlignment()._1 then print "logical sector 0 is not aligned"
```

Microsoft Learn: [STORAGE_ACCESS_ALIGNMENT_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_access_alignment_descriptor)

### GetStorageAccessBytesPerCacheLine

```freebasic
function GetStorageAccessBytesPerCacheLine( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (DWORD, DWORD)
```

Returns the size of the disk's cache line, in bytes; 0 when the disk does not say. It is the `BytesPerCacheLine` of the
[alignment descriptor](#getstorageaccessalignmentdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the value and 0, or 0 and the error code. A device that does not answer the alignment query,
as some USB and virtual disks do not, gives an error code.

**Example**

```freebasic
print "cache line: "; GetStorageAccessBytesPerCacheLine()._1
```

Microsoft Learn: [STORAGE_ACCESS_ALIGNMENT_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_access_alignment_descriptor)

### GetStorageAccessBytesOffsetForCacheAlignment

```freebasic
function GetStorageAccessBytesOffsetForCacheAlignment( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (DWORD, DWORD)
```

Returns the offset, in bytes, an access must start at to be aligned with the cache. It is the `BytesOffsetForCacheAlignment` of the
[alignment descriptor](#getstorageaccessalignmentdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the value and 0, or 0 and the error code. A device that does not answer the alignment query,
as some USB and virtual disks do not, gives an error code.

**Example**

```freebasic
print "cache offset: "; GetStorageAccessBytesOffsetForCacheAlignment()._1
```

Microsoft Learn: [STORAGE_ACCESS_ALIGNMENT_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_access_alignment_descriptor)

### GetStorageAccessAlignmentDescriptor

```freebasic
function GetStorageAccessAlignmentDescriptor( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (PSTORAGE_ACCESS_ALIGNMENT_DESCRIPTOR, DWORD)
```

Returns the device's `STORAGE_ACCESS_ALIGNMENT_DESCRIPTOR`, which holds the five values the
functions above return one at a time. Ask for it when you want more than one of them: each of
those functions opens the device and asks again.

The structure is allocated for you: free it with `Deallocate` when you are done.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** a pointer to the descriptor and 0, or 0 and the error code.

**Example**

```freebasic
var (pAlign, dwErr) = GetStorageAccessAlignmentDescriptor( "//./PhysicalDrive1" )
if dwErr then
    print GetWinErrMsg( dwErr )
else
    print "sectors: "; pAlign->BytesPerLogicalSector; " / "; pAlign->BytesPerPhysicalSector
    Deallocate( pAlign )
end if
```

Microsoft Learn: [STORAGE_ACCESS_ALIGNMENT_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_access_alignment_descriptor)

### GetStorageAdapterBusType

```freebasic
function GetStorageAdapterBusType( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (STORAGE_BUS_TYPE, DWORD)
```

Returns the bus of the adapter the disk is attached through, with the values of
[GetStorageDeviceBusType](#getstoragedevicebustype). For a disk in a USB enclosure the two can
differ.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the bus type and 0, or 0 and the error code.

**Example**

```freebasic
print "adapter bus:"; GetStorageAdapterBusType()._1
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterBusMajorVersion

```freebasic
function GetStorageAdapterBusMajorVersion( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (WORD, DWORD)
```

Returns the major version of the adapter's bus, if it has one: the `BusMajorVersion` of the
[adapter descriptor](#getstorageadapterdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the version and 0, or 0 and the error code.

**Example**

```freebasic
print "bus version "; GetStorageAdapterBusMajorVersion()._1; "."; GetStorageAdapterBusMinorVersion()._1
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterBusMinorVersion

```freebasic
function GetStorageAdapterBusMinorVersion( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (WORD, DWORD)
```

Returns the minor version of the adapter's bus, if it has one: the `BusMinorVersion` of the
[adapter descriptor](#getstorageadapterdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the version and 0, or 0 and the error code.

**Example**

```freebasic
var (nMinor, dwErr) = GetStorageAdapterBusMinorVersion( "//./PhysicalDrive1" )
if dwErr = 0 then print "minor version "; nMinor
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterMaximumTransferLength

```freebasic
function GetStorageAdapterMaximumTransferLength( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (DWORD, DWORD)
```

Returns the largest number of bytes the adapter moves in one transfer: the `MaximumTransferLength` of the [adapter descriptor](#getstorageadapterdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the value and 0, or 0 and the error code.

**Example**

```freebasic
print "max transfer:"; GetStorageAdapterMaximumTransferLength()._1 \ 1024; " KB"
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterMaximumPhysicalPages

```freebasic
function GetStorageAdapterMaximumPhysicalPages( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (DWORD, DWORD)
```

Returns the largest number of separate memory pages one transfer can gather from or scatter to: the `MaximumPhysicalPages` of the [adapter descriptor](#getstorageadapterdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the value and 0, or 0 and the error code.

**Example**

```freebasic
print "max pages: "; GetStorageAdapterMaximumPhysicalPages()._1
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterAlignmentMask

```freebasic
function GetStorageAdapterAlignmentMask( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (DWORD, DWORD)
```

Returns the alignment a transfer buffer needs: its address `and` the mask must be 0, so 1 asks for
an even address and 3 for a multiple of 4: the `AlignmentMask` of the [adapter descriptor](#getstorageadapterdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the value and 0, or 0 and the error code.

**Example**

```freebasic
var (nMask, dwErr) = GetStorageAdapterAlignmentMask()
dim pBuffer as any ptr = Allocate( 4096 )
if dwErr = 0 andalso ( cast( uinteger, pBuffer ) and nMask ) then print "buffer not aligned"
Deallocate( pBuffer )
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterAdapterUsesPio

```freebasic
function GetStorageAdapterAdapterUsesPio( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (BOOLEAN, DWORD)
```

Tells whether the adapter uses programmed I/O (PIO), so that its data buffers must be
system-space addresses mapped to physical memory: the `AdapterUsesPio` of the [adapter descriptor](#getstorageadapterdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** `true` or `false` and 0, or `false` and the error code.

**Example**

```freebasic
var (bYes, dwErr) = GetStorageAdapterAdapterUsesPio()
if dwErr = 0 then print "AdapterUsesPio: "; bYes
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterAdapterScansDown

```freebasic
function GetStorageAdapterAdapterScansDown( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (BOOLEAN, DWORD)
```

Tells whether the adapter scans for BIOS devices from its highest device number down. Only
legacy miniport drivers set it: the `AdapterScansDown` of the [adapter descriptor](#getstorageadapterdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** `true` or `false` and 0, or `false` and the error code.

**Example**

```freebasic
var (bYes, dwErr) = GetStorageAdapterAdapterScansDown()
if dwErr = 0 then print "AdapterScansDown: "; bYes
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterCommandQueueing

```freebasic
function GetStorageAdapterCommandQueueing( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (BOOLEAN, DWORD)
```

Tells whether the adapter supports SCSI tagged queuing or per-unit queues, or their non-SCSI
equivalent such as NCQ or NVMe queues: the `CommandQueueing` of the [adapter descriptor](#getstorageadapterdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** `true` or `false` and 0, or `false` and the error code.

**Example**

```freebasic
var (bYes, dwErr) = GetStorageAdapterCommandQueueing()
if dwErr = 0 then print "CommandQueueing: "; bYes
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterAcceleratedTransfer

```freebasic
function GetStorageAdapterAcceleratedTransfer( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (BOOLEAN, DWORD)
```

Tells whether the adapter supports synchronous transfers to speed up I/O: the `AcceleratedTransfer` of the [adapter descriptor](#getstorageadapterdescriptor).

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** `true` or `false` and 0, or `false` and the error code.

**Example**

```freebasic
var (bYes, dwErr) = GetStorageAdapterAcceleratedTransfer()
if dwErr = 0 then print "AcceleratedTransfer: "; bYes
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterSrbType

```freebasic
function GetStorageAdapterSrbType( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (BYTE, DWORD)
```

Returns the kind of request block the adapter's driver takes: the `SrbType` of the
[adapter descriptor](#getstorageadapterdescriptor).

| Value | Means |
| --- | --- |
| 0 | `SRB_TYPE_SCSI_REQUEST_BLOCK`: SCSI request blocks. |
| 1 | `SRB_TYPE_STORAGE_REQUEST_BLOCK`: extended request blocks. |

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** the type and 0, or **−1** (not 0, which is a type) and the error code.

**Example**

```freebasic
var (nSrb, dwErr) = GetStorageAdapterSrbType()
if dwErr = 0 then print iif( nSrb = 1, "extended SRBs", "SCSI SRBs" )
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetStorageAdapterDescriptor

```freebasic
function GetStorageAdapterDescriptor( byref wszPath as wstring = "//./PhysicalDrive0" ) _
    as (PSTORAGE_ADAPTER_DESCRIPTOR, DWORD)
```

Returns the `STORAGE_ADAPTER_DESCRIPTOR` of the adapter the disk is attached through, which
holds the values the `GetStorageAdapter…` functions above return one at a time. Ask for it
when you want more than one of them.

The structure is allocated for you: free it with `Deallocate` when you are done.

| Parameter | Meaning |
| --- | --- |
| `wszPath` | The device path. |

**Returns** a pointer to the descriptor and 0, or 0 and the error code.

**Example**

```freebasic
var (pAdapter, dwErr) = GetStorageAdapterDescriptor( "//./PhysicalDrive0" )
if dwErr = 0 then
    print "bus "; pAdapter->BusType; ", up to "; pAdapter->MaximumTransferLength; " bytes a transfer"
    Deallocate( pAdapter )
end if
```

Microsoft Learn: [STORAGE_ADAPTER_DESCRIPTOR](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ns-winioctl-storage_adapter_descriptor)

### GetVolumeDiskNumber

```freebasic
function GetVolumeDiskNumber( byref wszVolume as wstring ) as long
```

Returns the number of the disk a volume is on, the `n` of `//./PhysicalDriven`. A volume that
spans several disks gives the first.

| Parameter | Meaning |
| --- | --- |
| `wszVolume` | The volume path, such as `//./C:`. |

**Returns** the disk number, or −1 if the volume cannot be opened or asked. It returns no error
code.

**Example**

```freebasic
dim nDisk as int32 = GetVolumeDiskNumber( "//./C:" )
if nDisk >= 0 then print "C: is on PhysicalDrive"; nDisk
```

Microsoft Learn: [IOCTL_VOLUME_GET_VOLUME_DISK_EXTENTS](https://learn.microsoft.com/en-us/windows/win32/api/winioctl/ni-winioctl-ioctl_volume_get_volume_disk_extents)

## See also

- [Paths and files](SysWin-Paths-and-Files)
- [CBiosTable](CBiosTable): the firmware's own description of the hardware
