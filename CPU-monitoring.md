# CPU Monitoring Documentation

## Overview

PulseSense provides comprehensive CPU monitoring through three specialized modules:

- CPU Usage Monitoring
- Core Usage Monitoring
- Cache Monitoring

## CPU Usage Module

The `cpuusagesense` package provides real-time CPU usage monitoring:

```go
import "github.com/SerubanPeterShan/PulseSense/Baremetal/cpusense/cpuusagesense"

// Get current CPU usage as percentage
cpuUsage := cpuusagesense.GetCPUUsage()

// Monitor CPU continuously (updates every second)
go cpuusagesense.MonitorCPU()
```

## Core Usage Module

The `coresense` package offers core-level monitoring capabilities:

```go
import "github.com/SerubanPeterShan/PulseSense/Baremetal/cpusense/coresense"

// Get total number of CPU cores
numCPU := coresense.GetNumCPU()

// Monitor CPU usage by other services
usage, err := coresense.GetCPUUsageByOtherServices()
```

## Cache Monitoring

The `cachesense` package provides detailed CPU cache information:

```go
import "github.com/SerubanPeterShan/PulseSense/Baremetal/cpusense/cachesense"

cacheInfo, err := cachesense.GetCacheInfo()
// Returns:
// - L1 Data Cache size
// - L1 Instruction Cache size
// - L2 Cache size
// - L3 Cache size
```

## Platform Support

- **Windows**: Uses WMI for cache information, limited L1 cache data
- **Linux**: Full support via `/sys` filesystem
- **Other Platforms**: Not currently supported

## Best Practices

- Check for errors when calling functions that return error values
- Use goroutines for continuous monitoring
- Consider platform-specific limitations when accessing cache information
