# NetSentry

A high-performance Deep Packet Inspection (DPI) engine built in C++ for analyzing network traffic, extracting TLS SNI information, classifying applications, and enforcing customizable filtering rules.

## Features

- PCAP file parsing
- Ethernet, IPv4, TCP and UDP packet parsing
- TLS SNI extraction
- HTTP Host header detection
- Application classification
- Rule-based traffic filtering
- Multithreaded packet processing
- Traffic statistics and reporting

## Tech Stack

- C++17
- CMake
- STL
- Multithreading
- PCAP Processing

## Project Structure

```
include/
src/
dashboard/
docs/
samples/
tests/
reports/
```

## Roadmap

- Interactive Web Dashboard
- Live Traffic Visualization
- Flow Analytics
- JSON & CSV Report Export
- Configuration File Support
- Enhanced Rule Engine

## License

MIT License