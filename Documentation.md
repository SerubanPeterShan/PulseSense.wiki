# PulseSense

PulseSense is a comprehensive Go package for system monitoring, providing detailed insights into CPU, disk, memory, cache, and process usage across different platforms.

## Table of Contents

- [Installation](#installation)
- [Components](#components)
  - [CPU Monitoring](#cpu-monitoring)
  - [Disk Monitoring](#disk-monitoring)
  - [Memory Monitoring](#memory-monitoring)
  - [Process Monitoring](#process-monitoring)
- [Usage Examples](#usage-examples)
- [Platform Support](#platform-support)
- [Error Handling](#error-handling)
- [Notes](#notes)

## Installation

To install PulseSense, use the following Go command:

```bash
go get github.com/SerubanPeterShan/PulseSense
```

## Components

### CPU Monitoring

PulseSense provides three distinct CPU monitoring modules:

#### 1. CPU Usage Monitor
```go
import "github.com/SerubanPeterShan/PulseSense/Baremetal/cpusense/cpuusagesense"

// Get current CPU usage percentage
cpuUsage := cpuusagesense.GetCPUUsage()

// Monitor CPU usage continuously (prints every second)
go cpuusagesense.MonitorCPU()
```

#### 2. Core Usage Monitor
```go
import "github.com/SerubanPeterShan/PulseSense/Baremetal/cpusense/coresense"

// Get number of CPU cores
numCPU := coresense.GetNumCPU()

// Get CPU usage by other services
usage, err := coresense.GetCPUUsageByOtherServices()
```

#### 3. Cache Usage Monitor
```go
import "github.com/SerubanPeterShan/PulseSense/Baremetal/cpusense/cachesense"

// Get CPU cache information
cacheInfo, err := cachesense.GetCacheInfo()
if err == nil {
    fmt.Printf("L1 Data Cache: %d bytes\n", cacheInfo.L1d)
    fmt.Printf("L1 Instruction Cache: %d bytes\n", cacheInfo.L1i)
    fmt.Printf("L2 Cache: %d bytes\n", cacheInfo.L2)
    fmt.Printf("L3 Cache: %d bytes\n", cacheInfo.L3)
}
```

### Disk Monitoring

```go
import "github.com/SerubanPeterShan/PulseSense/Baremetal/disksense"

// Get disk information
disks, err := disksense.GetDiskInfo()
if err == nil {
    for _, disk := range disks {
        fmt.Printf("Mount Point: %s\n", disk.MountPoint)
        fmt.Printf("Usage: %.2f%%\n", disk.Usage)
    }
}

// Print formatted disk information
disksense.PrintDiskInfo()

// Monitor disk usage continuously (updates every 5 seconds)
go disksense.MonitorDiskInfo(5 * time.Second)
```

### Memory Monitoring

```go
import "github.com/SerubanPeterShan/PulseSense/Baremetal/memorysense"

// Get memory statistics
stats, err := memorysense.GetMemoryStats()
if err == nil {
    fmt.Printf("Total Memory: %d MB\n", stats.Total/1024/1024)
    fmt.Printf("Usage: %.2f%%\n", stats.Usage)
}

// Print memory statistics
memorysense.PrintMemoryStats()

// Monitor memory continuously (updates every second)
go memorysense.MonitorMemory(1 * time.Second)
```

### Process Monitoring

```go
import "github.com/SerubanPeterShan/PulseSense/Baremetal/processsense"

// Get list of running processes
monitor := // Get platform-specific implementation
processes, err := monitor.GetProcessList()
if err == nil {
    for _, proc := range processes {
        fmt.Printf("PID: %d, Name: %s\n", proc.PID, proc.Name)
    }
}

// Get statistics for a specific process
stats, err := monitor.GetProcessStats(1234) // Replace with actual PID
if err == nil {
    fmt.Printf("Memory Usage: %d bytes\n", stats.MemoryUsage)
    fmt.Printf("CPU Usage: %.2f%%\n", stats.CPUUsage)
}
```

The ProcessSense module provides:
- Process listing with PID and name information
- Per-process memory usage tracking
- Per-process CPU usage monitoring
- Platform-independent interface for process monitoring

Types:
```go
type ProcessInfo struct {
    PID  int32
    Name string
}

type ProcessStats struct {
    MemoryUsage uint64  // in bytes
    CPUUsage    float64 // percentage
}
```

## Usage Examples

### Complete Monitoring Example

```go
package main

import (
    "fmt"
    "time"
    "github.com/SerubanPeterShan/PulseSense/Baremetal/cpusense/cpuusagesense"
    "github.com/SerubanPeterShan/PulseSense/Baremetal/disksense"
    "github.com/SerubanPeterShan/PulseSense/Baremetal/memorysense"
)

func main() {
    // Start monitoring routines
    go cpuusagesense.MonitorCPU()
    go disksense.MonitorDiskInfo(5 * time.Second)
    go memorysense.MonitorMemory()

    // Keep the program running
    select {}
}
```

## Platform Support

PulseSense is designed to work across different platforms with the following considerations:

- **Windows**
  - Full support for basic monitoring features
  - Limited L1 cache information availability
  - Uses Windows Management Instrumentation (WMI) for hardware data

- **Linux**
  - Complete support for all features
  - Full cache information access
  - Uses `/proc` and `/sys` filesystems for hardware data

- **Other Platforms**
  - Limited or no support
  - Some features may not work as expected

## Error Handling

PulseSense functions that can fail return an error value. Always check for errors:

```go
if err != nil {
    fmt.Printf("Error: %v\n", err)
    // Handle error appropriately
}
```

## Notes

- This package is currently a pet project and should be thoroughly tested before use in production environments
- All measurements are returned in bytes unless otherwise specified
- CPU and memory usage are reported as percentages
- Monitoring functions run indefinitely when started as goroutines
- Some features may require elevated privileges on certain systems
- Process monitoring may require elevated privileges on some systems
- Process statistics are captured at the moment of query and represent a snapshot
- Some process information may be limited based on user permissions