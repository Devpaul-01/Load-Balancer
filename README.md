# Go Load Balancer

A lightweight, production-ready load balancer written in Go that distributes incoming HTTP traffic across multiple backend servers using round-robin algorithm with automatic health checking and retry mechanisms.

## Features

- **Round-Robin Load Balancing** - Distributes requests evenly across all healthy backends
- **Automatic Health Checks** - Periodically checks backend health every 2 minutes
- **Retry Mechanism** - Retries failed requests up to 3 times with 10ms delays
- **Fault Tolerance** - Automatically marks dead backends and skips them
- **Context-Aware Retries** - Tracks retry attempts per request
- **Graceful Error Handling** - Returns 503 when no backends are available

## How It Works

1. Load balancer receives incoming HTTP request
2. Selects next healthy backend using round-robin
3. Forwards request via reverse proxy
4. If backend fails:
   - Retries same backend up to 3 times
   - Marks backend as dead after 3 failures
   - Attempts different backend
   - Returns 503 after max attempts

## Prerequisites

- Go 1.16 or higher

## Installation

```bash
git clone https://github.com/yourusername/go-loadbalancer.git
cd go-loadbalancer
```

Usage

Start the Load Balancer

```bash
go run main.go -backends "http://localhost:8081,http://localhost:8082,http://localhost:8083" -port 8080
```

Command Line Flags

Flag Description Default Example
-backends Comma-separated list of backend URLs Required http://localhost:8081,http://localhost:8082
-port Port for load balancer to listen on 3030 -port 8080

Testing with Simple Backends

Create test backend servers:

backend1.go

```go
package main

import (
    "fmt"
    "net/http"
)

func main() {
    http.HandleFunc("/", func(w http.ResponseWriter, r *http.Request) {
        fmt.Fprintf(w, "Response from Backend 1 (port 8081)")
    })
    http.ListenAndServe(":8081", nil)
}
```

Run multiple backends:

```bash
# Terminal 1 - Backend 1
go run backend1.go

# Terminal 2 - Backend 2 (change port to 8082)
go run backend2.go

# Terminal 3 - Backend 3 (change port to 8083)
go run backend3.go

# Terminal 4 - Load Balancer
go run main.go -backends "http://localhost:8081,http://localhost:8082,http://localhost:8083" -port 8080
```

Send Test Requests

```bash
curl http://localhost:8080/
```

Round-robin output:

```
Response from Backend 1 (port 8081)
Response from Backend 2 (port 8082)
Response from Backend 3 (port 8083)
Response from Backend 1 (port 8081)
...
```

Architecture

```
Client Request
     │
     ▼
Load Balancer (Port 8080)
     │
     ├──► Backend 1 (Port 8081) - Healthy
     ├──► Backend 2 (Port 8082) - Healthy  
     └──► Backend 3 (Port 8083) - Dead (skipped)
```

Key Components

Backend Struct

· Stores backend URL, health status, and reverse proxy
· Thread-safe health status with RWMutex

ServerPool Struct

· Manages collection of backends
· Atomic round-robin index selection
· Health checking and status management

Retry Logic

· Retries failed requests to same backend (max 3 retries)
· Attempts different backends (max 3 attempts)
· 10ms delay between retries

Health Checking

· Automatic health checks run every 2 minutes
· TCP connection test to backend host:port
· Dead backends are skipped automatically

Error Handling

Scenario Response
No backends configured log.Fatal on startup
All backends dead 503 Service Unavailable
Backend unreachable Retry logic + mark dead
Max attempts exceeded 503 Service Unavailable

Performance

· Atomic operations for index selection (no mutex contention)
· Concurrent request handling
· Non-blocking health checks
· Lightweight TCP health checks

Production Considerations

For production use, consider adding:

· TLS/HTTPS support - Add certificates for secure communication
· Metrics endpoint - /metrics for Prometheus integration
· More algorithms - Weighted round-robin, least connections
· Config file support - YAML/JSON configuration
· Request logging - Structured logging with request IDs
· Rate limiting - Per-backend rate limits
· Circuit breaker - Prevent cascading failures
· Docker support - Containerized deployment

License

MIT

Contributing

Pull requests are welcome. For major changes, please open an issue first.

Author

Your Name

Acknowledgements

Built with Go's standard library - no external dependencies required.
