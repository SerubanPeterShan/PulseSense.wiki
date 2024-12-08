# PulseSense

PulseSense is a comprehensive Go package for system monitoring, providing detailed insights into CPU, disk, memory, cache, and process usage across different platforms.

## Installation

```bash
go get github.com/SerubanPeterShan/PulseSense
```

## Quick Start

Here's a simple example of how to use PulseSense in your Go code:

```go
package main

import (
    "fmt"
    "github.com/SerubanPeterShan/PulseSense"
)

func main() {
    // Initialize system monitor
    monitor := pulsesense.New()

    // Get CPU usage
    cpuInfo, _ := monitor.GetCPUInfo()
    fmt.Printf("CPU Usage: %.2f%%\n", cpuInfo.Usage)

    // Get memory stats
    memInfo, _ := monitor.GetMemoryInfo()
    fmt.Printf("Memory Used: %d MB\n", memInfo.Used/1024/1024)

    // Get disk usage
    diskInfo, _ := monitor.GetDiskInfo()
    fmt.Printf("Disk Usage: %.2f%%\n", diskInfo.UsagePercent)
}
```

## Features

- 🔄 Real-time CPU utilization monitoring
- 💾 Memory usage and statistics
- 💿 Disk I/O and storage metrics
- 📊 Process monitoring
- 🌐 Cross-platform support (Windows, Linux)
