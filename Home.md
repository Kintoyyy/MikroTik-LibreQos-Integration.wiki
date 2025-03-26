# LibreQoS MikroTik Integration

![LibreQoS Logo](https://repository-images.githubusercontent.com/300655346/51d57431-db98-4c0b-9049-04f45df3c830)

A real-time synchronization system between MikroTik routers (PPPoE, Hotspot, DHCP) and LibreQoS's ShapedDevices.csv

## Table of Contents
1. [Overview](#overview)
2. [Features](#features)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Network Topology](#network-topology)
6. [Service Management](#service-management)
7. [Troubleshooting](#troubleshooting)
8. [Development](#development)
9. [Contributing](#contributing)
10. [License](#license)

## Overview

This system automatically synchronizes MikroTik router users (PPPoE, Hotspot, and DHCP clients) with LibreQoS's traffic shaping system by maintaining an up-to-date `ShapedDevices.csv` file and optional `network.json` configuration.

## Features

- **Real-time synchronization** of:
  - Active PPPoE users
  - Active Hotspot sessions
  - DHCP lease clients
- **Automatic bandwidth calculation** based on MikroTik profiles
- **Duplicate IP detection** to prevent conflicts
- **Flexible network topology** configuration
- **Systemd service** for reliable operation
- **Comprehensive logging** for monitoring and troubleshooting

## Installation

### Prerequisites
- Python 3.7+
- MikroTik RouterOS with API access enabled
- LibreQoS installed and configured

### Installation Steps

More detailed installation guide [here](https://github.com/Kintoyyy/MikroTik-LibreQos-Integration/blob/main/Installation.md)

```bash
git clone https://github.com/Kintoyyy/MikroTik-LibreQos-Integration
cd MikroTik-LibreQos-Integration
chmod +x install_updatecsv.sh
sudo ./install_updatecsv.sh
```

This will:
1. Install the script to `/opt/libreqos/src/`
2. Create a systemd service (`updatecsv.service`)
3. Set up log rotation

## Configuration

Edit the configuration file at `/opt/libreqos/src/config.json`:

```json
{
    "flat_network": false,
    "no_parent": false,
    "preserve_network_config": false,
    "routers": [
        {
            "name": "Mikrotik 1",
            "address": "192.168.88.1",
            "port": 8728,
            "username": "admin",
            "password": "password",
            "dhcp": {
                "enabled": true,
                "download_limit_mbps": 1000,
                "upload_limit_mbps": 1000,
                "dhcp_server": [
                    "dhcp1",
                    "dhcp2"
                ]
            },
            "hotspot": {
                "enabled": true,
                "include_mac": true,
                "download_limit_mbps": 10,
                "upload_limit_mbps": 10
            },
            "pppoe": {
                "enabled": true,
                "per_plan_node": true
            }
        }
    ]
}
```

### Configuration Options

| Parameter | Description | Default |
|-----------|-------------|---------|
| `flat_network` | Single-level network hierarchy | false |
| `no_parent` | No parent nodes in hierarchy | false |
| `preserve_network_config` | Keep existing network.json | false |
| `routers[].hotspot.enabled` | Enable Hotspot sync | false |
| `routers[].pppoe.enabled` | Enable PPPoE sync | false |
| `routers[].pppoe.per_plan_node` | Create nodes per PPP profile | false |

## Network Topology

The script manages three types of network nodes:

1. **Router Nodes**: Represent entire routers (e.g., "Main-Router")
2. **Service Nodes**: Represent service types (e.g., "PPP-Main-Router")
3. **Plan Nodes**: Represent PPPoE profiles (e.g., "PLAN-10Mbps-Main-Router")

Example hierarchy:
```
Main-Router
├── PPP-Main-Router
│   ├── PLANS-10Mbps-Main-Router
│   └── PLANS-20Mbps-Main-Router
└── HS-Main-Router
```

## Service Management

### Start/Stop Service
```bash
sudo systemctl start updatecsv.service
sudo systemctl stop updatecsv.service
```

### Enable on Boot
```bash
sudo systemctl enable updatecsv.service
```

### View Logs
```bash
# Follow logs in real-time
journalctl -u updatecsv.service -f

# Show last 100 entries
journalctl -u updatecsv.service -n 100

# Export logs to file
journalctl -u updatecsv.service > updatecsv_logs.txt
```

## Troubleshooting

### Common Issues

| Symptom | Solution |
|---------|----------|
| Connection failures | Verify API credentials in config.json |
| Missing users | Check if services are enabled in config |
| CSV not updating | Check journalctl logs |
| Duplicate IPs | Review DHCP lease conflicts |

### Debug Mode
Edit the systemd service file to increase logging level:
```bash
sudo nano /etc/systemd/system/updatecsv.service
```
Add `--loglevel=DEBUG` to the ExecStart command

## Development

### Code Structure
- `updatecsv.py`: Main synchronization script
- `config.json`: Configuration file
- `install_updatecsv.sh`: Installation script
- `uninstall.sh`: Uninstallation script

### Dependencies
```bash
pip install routeros_api
```

### Testing
Run in foreground for testing:
```bash
python3 /opt/libreqos/src/updatecsv.py
```

## Contributing

Contributions are welcome! Please:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request


## Support

If this project helps you, consider supporting development:
- [PayPal](https://paypal.me/Kintoyyyy)
- [Buy Me a Coffee](https://www.buymeacoffee.com/kintoyyy)
<img src="https://i.imgur.com/nfxbhOv.jpeg" alt="LibreQoS MikroTik Sync" width="500" />
```