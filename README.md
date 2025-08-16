# Gemini Experiments - IxNetwork BGP Demo

This project demonstrates automated BGP (Border Gateway Protocol) testing using Keysight IxNetwork, a Layer 2/3 network testing platform. The system provides end-to-end automation for BGP protocol testing with comprehensive reporting and visualization capabilities.

## 🚀 Features

- **Automated Port Discovery**: Automatic detection of available NOVUS ports from Ixia chassis
- **BGP Protocol Testing**: Complete BGP session establishment and traffic testing
- **Real-time Statistics**: Flow statistics collection with loss percentage analysis
- **Notion Integration**: Automated results storage in Notion pages
- **HTML Reporting**: Bootstrap-based web interface for results visualization
- **Session Management**: Automated IxNetwork session lifecycle management

## 📋 Prerequisites

- Keysight IxNetwork chassis with NOVUS cards
- Access to IxNetwork API server (default: `10.36.231.231`)
- BGP configuration file (`bgp_ngpf.ixncfg`)
- MCP servers configured:
  - `ixnetwork-test-mcp`
  - `ixia-inventory`
  - `MCP-DOCKER` (for Notion integration)
  - `mcp-timeserver`

## 🔧 Configuration

The BGP demo is configured via the `.gemini/commands/ixnetwork/bgp.toml` file with the following parameters:

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `api_server` | string | `10.36.231.231` | IxNetwork API server IP |
| `auto_discover_ports` | boolean | `true` | Enable automatic port discovery |
| `port_1` | string | `10.36.231.231;3;15` | Manual port 1 (if auto_discover_ports=false) |
| `port_2` | string | `10.36.231.231;3;16` | Manual port 2 (if auto_discover_ports=false) |
| `traffic_duration` | integer | `25` | Traffic test duration in seconds |
| `configuration_file` | string | `/Users/ashwjosh/ixnetwork-mcp/ixia_configuration_files/bgp_ngpf.ixncfg` | BGP config file path |

## 🔄 BGP Demo Workflow

```mermaid
flowchart TD
    A[Start BGP Demo] --> B{auto_discover_ports?}
    
    B -->|True| C[Get NOVUS Cards from Chassis]
    B -->|False| D[Use Manual Ports]
    
    C --> E[Get 2 UP & Free Ports]
    E --> F[Save port1 & port2]
    D --> F
    
    F --> G[Create IxNetwork Session]
    G --> H[Load BGP Configuration]
    H --> I[Connect Ports]
    I --> J[Start All Protocols]
    J --> K[Run Traffic for Duration]
    K --> L[Stop Protocols]
    L --> M[Stop Traffic]
    M --> N[Get Flow Statistics]
    
    N --> O[Write Results to Notion]
    O --> P[Read Notion Page]
    P --> Q[Generate HTML Report]
    Q --> R[Start Local HTTP Server]
    R --> S[Delete IxNetwork Session]
    S --> T[End Demo]
    
    style A fill:#e1f5fe
    style T fill:#c8e6c9
    style N fill:#fff3e0
    style Q fill:#f3e5f5
```

## 📊 Statistics Collected

The system collects the following flow statistics:
- **Flow Groups**: Identified traffic flow groups
- **Tx Frames**: Transmitted frame count
- **Rx Frames**: Received frame count  
- **Loss %**: Packet loss percentage

## 📁 Project Structure

```
gemini-experiments/
├── .gemini/
│   └── commands/
│       └── ixnetwork/
│           └── bgp.toml          # BGP demo configuration
├── bgp_demo_stats.html          # Generated statistics report
├── index.html                   # Notion content display
└── README.md                    # This file
```

## 🎯 Usage

### Running the BGP Demo

1. **Automatic Port Discovery** (Recommended):
   ```bash
   # Uses auto_discover_ports=true by default
   # Automatically finds available NOVUS ports
   ```

2. **Manual Port Selection**:
   ```bash
   # Set auto_discover_ports=false
   # Specify custom ports in bgp.toml
   ```

### Output Files

- **`bgp_demo_stats.html`**: Bootstrap-styled HTML report with traffic statistics
- **Notion Page**: Results stored in page ID `25115b91-8eb1-81f1-a566-d2d73626337e`
- **Local HTTP Server**: Serves the HTML report for easy viewing

## 🔍 Sample Results

The system generates comprehensive reports showing:
- Timestamp of each test run
- Flow group statistics
- Zero packet loss verification
- High throughput validation (25M+ frames)

## 🛠️ Technical Details

### MCP Server Integration

- **ixnetwork-test-mcp**: Core IxNetwork operations
- **ixia-inventory**: Hardware inventory management
- **MCP-DOCKER**: Notion API integration
- **mcp-timeserver**: Time-based operations

### Protocol Stack

- **BGP**: Border Gateway Protocol for routing
- **Layer 2/3**: Network layer testing
- **Traffic Generation**: Automated traffic patterns
- **Statistics Collection**: Real-time performance metrics

## 📈 Performance Metrics

Typical results show:
- **Zero Packet Loss**: 0.000% loss across all flow groups
- **High Throughput**: 25M+ frames transmitted/received
- **Consistent Performance**: Reliable BGP session establishment
- **Fast Execution**: Complete test cycle in ~30 seconds

## 🔧 Troubleshooting

### Common Issues

1. **Port Unavailable**: Ensure NOVUS cards have free ports
2. **Configuration File Missing**: Verify BGP config file path
3. **API Server Unreachable**: Check network connectivity to IxNetwork chassis
4. **Notion Access**: Verify MCP-DOCKER credentials

### Debug Steps

1. Test connection to IxNetwork chassis
2. Verify port availability using ixia-inventory
3. Check configuration file accessibility
4. Validate Notion page permissions

## 📝 License

This project is part of the Gemini Experiments workspace for network testing automation.

---

**Note**: This system requires proper access to Keysight IxNetwork hardware and associated MCP servers for full functionality.
