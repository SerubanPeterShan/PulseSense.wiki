# Memory Monitoring Documentation

PulseSense provides comprehensive memory monitoring capabilities through the `memorysense` package. This module offers detailed insights into system memory usage across different platforms.

## Features

- Real-time memory statistics tracking
- Cross-platform support (Windows and Linux)
- Memory usage percentage calculation
- Available and used memory monitoring
- Memory statistics in various units (GB, MB, KB)

## Usage

```go
import "github.com/SerubanPeterShan/PulseSense/Baremetal/memorysense"

// Get current memory statistics
stats, err := memorysense.GetMemoryStats()
if err == nil {
    fmt.Printf("Total Memory: %.2f GB\n", float64(stats.Total)/(1024*1024*1024))
    fmt.Printf("Available Memory: %.2f GB\n", float64(stats.Available)/(1024*1024*1024))
    fmt.Printf("Used Memory: %.2f GB\n", float64(stats.Used)/(1024*1024*1024))
    fmt.Printf("Memory Usage: %.1f%%\n", stats.Usage)
}
```

## Platform-Specific Implementation

### Linux

- Uses `/proc/meminfo` for memory information
- Provides detailed memory statistics including buffers and cache
- High precision and reliability

### Windows

- Uses Windows Management Instrumentation (WMI)
- Provides total and free physical memory information
- Compatible with all modern Windows versions

## Notes

- All memory values are returned in bytes
- Memory usage is calculated as a percentage
- Error handling is recommended for robust applications
- Supports real-time monitoring capabilities
