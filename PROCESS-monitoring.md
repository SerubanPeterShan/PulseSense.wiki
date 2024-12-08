# Process Monitoring Documentation

## ProcessInfo

Represents basic information about a system process.

### Fields

- `PID` (int32): Process ID, a unique identifier for the running process
- `Name` (string): Name of the process

## ProcessStats

Contains performance statistics for a specific process.

### Fields - ProcessStats

- `MemoryUsage` (uint64): Memory consumption in bytes
- `CPUUsage` (float64): CPU utilization as a percentage (0-100)

## ProcessMonitor Interface

Defines methods for monitoring system processes.

### Basic Methods

- `GetProcessList() ([]ProcessInfo, error)`: Retrieves a list of all running processes
- `GetProcessStats(pid int32) (*ProcessStats, error)`: Gets performance statistics for a specific process ID

### Advanced Methods

- `WatchProcess(pid int32, interval time.Duration) (<-chan ProcessStats, error)`: Continuously monitors a process
- `GetProcessTree(pid int32) ([]ProcessInfo, error)`: Gets child processes hierarchy
- `FilterProcesses(filter func(ProcessInfo) bool) ([]ProcessInfo, error)`: Returns filtered process list

### Usage

The ProcessMonitor interface should be implemented by platform-specific monitors to provide
process monitoring capabilities. This allows for consistent process monitoring across different
operating systems while handling platform-specific implementation details internally.

### Implementation Notes

- Process statistics represent a snapshot at the time of query
- Memory usage is always reported in bytes
- CPU usage is normalized to percentage (0-100)
- Some operations may require elevated privileges
- Implementations should handle platform-specific error cases

### Example Code - Basic Usage

```go
// Basic implementation example
func main() {
    monitor := &WindowsProcessMonitor{}
    processes, err := monitor.GetProcessList()
    if err != nil {
        log.Fatal(err)
    }
    
    for _, proc := range processes {
        stats, err := monitor.GetProcessStats(proc.PID)
        if err != nil {
            continue
        }
        fmt.Printf("Process: %s (PID: %d) Memory: %d bytes CPU: %.2f%%\n",
            proc.Name, proc.PID, stats.MemoryUsage, stats.CPUUsage)
    }
}
```

### Example Code - Advanced Usage

```go
// Advanced implementation example
func monitorCriticalProcess(monitor ProcessMonitor, pid int32) {
    // Watch process with updates every second
    statsChan, err := monitor.WatchProcess(pid, time.Second)
    if err != nil {
        log.Fatal(err)
    }

    // Get process tree
    children, err := monitor.GetProcessTree(pid)
    if err != nil {
        log.Fatal(err)
    }

    // Filter high CPU processes
    highCPU, err := monitor.FilterProcesses(func(p ProcessInfo) bool {
        stats, _ := monitor.GetProcessStats(p.PID)
        return stats != nil && stats.CPUUsage > 80
    })
    if err != nil {
        log.Fatal(err)
    }

    // Process monitoring loop
    for stats := range statsChan {
        if stats.CPUUsage > 90 {
            fmt.Println("High CPU usage detected!")
        }
    }
}
```
