# DNS Resolver

A lightweight, zero-dependency DNS resolver written in Go that performs raw DNS queries over UDP and parses responses without using any external DNS libraries.

## Features

- Multiple Record Types** - Supports A, AAAA, MX, TXT, and NS records
- Fast & Lightweight** - No external dependencies, pure Go implementation
- Custom DNS Servers** - Query any DNS server (Google, Cloudflare, Quad9, etc.)
- Verbose Mode** - Debug DNS protocol details and packet structure
- Single Binary** - Compile once, run anywhere with zero configuration
- Resilient** - Built-in timeouts and error handling

## Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/dns-resolver.git

# Run directly
./dsnresolver example.com

# Build binary
./dsnresolver google.com -type AAAA
