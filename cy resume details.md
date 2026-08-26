This project is a Go concurrency demonstration with two modules:
What it does
1. Task Processor (cmd/task) - CPU-bound parallelism benchmark
- Compares serial vs parallel execution of CPU-intensive tasks
- Three workload types: prime generation, SHA-256 hashing, Fibonacci
- Measures speedup factor, throughput, and task scaling
2. IP Scanner (cmd/scan) - I/O-bound network scanner (Nmap/Angry IP Scanner style)
- Host discovery: ICMP ping + TCP connect fallback (ports 80/443)
- Port scanning with configurable port lists/ranges
- Banner grabbing & service detection
- Reverse DNS lookup with caching
- Rate limiting, live progress table, graceful shutdown
- Exports to CSV, JSON, TXT, and HTML reports
Technologies used
- Language: Go 1.21
- Dependencies (minimal):
- golang.org/x/net - raw sockets for ICMP ping
- golang.org/x/time - rate limiting
- golang.org/x/sys - indirect dependency
Architecture
Both use the worker pool pattern: generator → buffered channel → fixed goroutine workers → collector, with sync.WaitGroup for synchronization. The task processor shows linear speedup up to CPU cores; the scanner plateaus due to network I/O limits.

name of the project:Go Concurrency Showcase: Worker Pools for CPU & I/O-Bound Parallelism

## certificates
- cisco Introduction to Cybersecurity
offered by Networking Academy
through the Cisco Networking Academy program.

- delloite cybersecurity job simulation

# one more project
