# Disk Monitoring Package Documentation

## Overview

The `disksense` package provides functionality for monitoring and retrieving information about disk drives and storage devices in a system. It offers a comprehensive way to gather metrics about disk usage, health status, and storage characteristics.

## Core Types

### DriveType

An enumeration representing different types of storage devices:

- `Unknown`: Unidentified storage type
- `HDD`: Hard Disk Drive
- `SSD`: Solid State Drive
- `Network`: Network-attached storage
- `Removable`: Removable media
- `OpticalDrive`: CD/DVD drives

### DiskStatus

Represents the health and operational status of a disk:

- `IsHealthy`: Boolean indicating disk health
- `ReadOnly`: Boolean indicating if disk is in read-only mode
- `Error`: String containing error information if any

### DiskInfo

Main structure containing comprehensive disk information:

- `Path`: Disk device path
- `Label`: Disk label or name
- `DriveType`: Type of storage device
- `Total`: Total capacity in bytes
- `Free`: Available space in bytes
- `Used`: Used space in bytes
- `Usage`: Usage percentage
- `MountPoint`: Mount point path
- `FileSystem`: Filesystem type
- `Status`: Current disk status

## Key Functions

### Size Formatting

- `ByteSize(bytes uint64)`: Converts byte values to human-readable format (KB, MB, GB, etc.)
- `TotalReadable()`: Returns formatted total disk size
- `FreeReadable()`: Returns formatted free space
- `UsedReadable()`: Returns formatted used space

### Space Management

- `IsLowSpace(threshold float64)`: Checks if available space is below specified threshold

### Disk Information Retrieval

- `GetDiskInfo()`: Returns information about all available disks
- `GetDiskByPath(path string)`: Retrieves disk information for a specific path

## Usage Examples

### Basic Disk Information

```go
// Get information for all disks
disks, err := disksense.GetDiskInfo()
if err != nil {
    log.Fatal(err)
}

for _, disk := range disks {
    fmt.Printf("Disk: %s\n", disk.Label)
    fmt.Printf("Total: %s\n", disk.TotalReadable())
    fmt.Printf("Used: %s\n", disk.UsedReadable())
    fmt.Printf("Type: %s\n", disk.DriveType)
}
```

### Space Monitoring

```go
disk, err := disksense.GetDiskByPath("/")
if err != nil {
    log.Fatal(err)
}

// Check if disk space is below 10%
if disk.IsLowSpace(10.0) {
    fmt.Println("Warning: Low disk space!")
}
```

### Health Status Check

```go
disk, err := disksense.GetDiskByPath("/data")
if err != nil {
    log.Fatal(err)
}

if !disk.Status.IsHealthy {
    fmt.Printf("Disk error: %s\n", disk.Status.Error)
}
```