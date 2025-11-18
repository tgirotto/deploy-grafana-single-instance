# Deploy Grafana Single Instance

A composition action that automates the complete deployment of a Grafana instance on a DigitalOcean droplet. This action handles the entire workflow from SSH key generation to Grafana installation.

## Overview

This action orchestrates a multi-step deployment process:

1. **Generate SSH Key Pair**: Creates a new RSA SSH key pair for secure access
2. **Create DigitalOcean SSH Key**: Uploads the public key to DigitalOcean
3. **Create Droplet**: Provisions a new DigitalOcean droplet with the SSH key embedded
4. **Wait for Droplet**: Allows time for the droplet to initialize
5. **Get Droplet Status**: Retrieves the droplet's IP address and status
6. **Install Grafana**: Installs Grafana OSS on the droplet via SSH

## Inputs

The action expects the following inputs:

| Input | Type | Required | Description |
|-------|------|----------|-------------|
| `droplet_config` | `DigitalOceanDropletConfig` | Yes | Configuration object for the DigitalOcean droplet (see Types section) |
| `ssh_user` | string | Yes | SSH username to use when connecting to the droplet (e.g., `root`, `ubuntu`) |

### DigitalOceanDropletConfig Type

The `droplet_config` input is an object with the following properties:

| Property | Type | Required | Description |
|----------|------|----------|-------------|
| `api_token` | string | Yes | DigitalOcean API token |
| `name` | string | Yes | Name of the droplet |
| `region` | string | Yes | Region slug (e.g., `nyc1`, `nyc3`, `sfo3`) |
| `size` | string | Yes | Size slug (e.g., `s-1vcpu-1gb`, `s-2vcpu-2gb`) |
| `image` | string | Yes | Image slug or ID (e.g., `ubuntu-22-04-x64`) |
| `backups` | boolean | No | Enable backups (default: `false`) |
| `ipv6` | boolean | No | Enable IPv6 (default: `false`) |
| `monitoring` | boolean | No | Enable monitoring (default: `false`) |
| `tags` | array | No | Array of tag strings to apply to the droplet |
| `user_data` | string | No | User data script to run on first boot |

## Usage

### Basic Example

```json
{
  "droplet_config": {
    "api_token": "your-digital-ocean-api-token",
    "name": "grafana-instance",
    "region": "nyc3",
    "size": "s-2vcpu-2gb",
    "image": "ubuntu-22-04-x64",
    "backups": false,
    "ipv6": false,
    "monitoring": true,
    "tags": ["grafana", "monitoring"],
    "user_data": ""
  },
  "ssh_user": "root"
}
```

### With User Data Script

```json
{
  "droplet_config": {
    "api_token": "your-digital-ocean-api-token",
    "name": "grafana-production",
    "region": "sfo3",
    "size": "s-4vcpu-8gb",
    "image": "ubuntu-22-04-x64",
    "backups": true,
    "ipv6": true,
    "monitoring": true,
    "tags": ["grafana", "production", "monitoring"],
    "user_data": "#!/bin/bash\napt-get update\napt-get install -y curl"
  },
  "ssh_user": "ubuntu"
}
```

## Outputs

The action provides the following output:

| Output | Type | Description |
|--------|------|-------------|
| `install_grafana_result` | string | The stdout output from the Grafana installation, containing installation progress and status |

## Workflow Steps

### 1. SSH Key Generation
- Generates a new 2048-bit RSA SSH key pair
- The private key is used for SSH authentication
- The public key is uploaded to DigitalOcean

### 2. DigitalOcean SSH Key Creation
- Uploads the generated public key to DigitalOcean
- Returns the SSH key ID for use in droplet creation

### 3. Droplet Creation
- Creates a new DigitalOcean droplet with the specified configuration
- Embeds the generated SSH key for secure access
- Waits for the droplet to become active

### 4. Droplet Initialization Wait
- Waits 30 seconds to allow the droplet to fully initialize
- Ensures SSH service is ready before attempting connection

### 5. Droplet Status Retrieval
- Fetches the current droplet status and network information
- Extracts the IPv4 address for SSH connection

### 6. Grafana Installation
- Connects to the droplet via SSH using the generated private key
- Downloads and executes the Grafana installation script
- Installs Grafana OSS with all required dependencies
- Starts and enables the Grafana service

## Grafana Access

After successful deployment:

- **URL**: `http://<droplet-ip>:3000`
- **Default credentials**: 
  - Username: `admin`
  - Password: `admin`

⚠️ **Security Note**: 
- Change the default Grafana password immediately after first login
- The SSH private key is generated during execution - ensure it's stored securely if you need to access the droplet later
- Consider setting up a firewall to restrict access to port 3000

## Requirements

- **DigitalOcean Account**: Valid DigitalOcean API token with appropriate permissions
- **Network Access**: Internet connectivity to download Grafana packages
- **Permissions**: The action requires network permissions for HTTP/HTTPS access

## Error Handling

The action includes error handling at each step:

- **SSH Key Generation**: Validates key generation success
- **Droplet Creation**: Waits for droplet to become active before proceeding
- **SSH Connection**: Retries and validates connection before installation
- **Grafana Installation**: Includes retry logic for package manager operations

## Composition Structure

This action orchestrates the following sub-actions:

1. **`ssh_keygen`**: Uses `starthubhq/ssh-keygen:0.0.1` to generate SSH key pair
2. **`do_create_ssh_key`**: Uses `starthubhq/do-create-ssh-key:0.0.1` to upload SSH key
3. **`create_droplet`**: Uses `starthubhq/do-create-droplet-sync:0.0.2` to create droplet
4. **`sleep`**: Uses `std/sleep:0.0.1` to wait for droplet initialization
5. **`get_droplet_status`**: Uses `starthubhq/do-get-droplet:0.0.1` to get droplet IP
6. **`install_grafana`**: Uses `starthubhq/install-grafana:0.0.1` to install Grafana

## Permissions

The action requires the following permissions:

- **File System**: `read` - For reading configuration
- **Network**: `http`, `https` - For API calls and downloading Grafana packages

## Notes

- The SSH key pair is generated fresh for each deployment
- The droplet is created with the SSH key embedded, allowing passwordless access
- The action waits for the droplet to be fully ready before attempting installation
- Grafana is installed as a system service and will start automatically on boot
- The installation is idempotent - running it multiple times is safe
- All DigitalOcean resources created during execution will persist after the action completes

## Cost Considerations

- DigitalOcean droplets are billed hourly
- The droplet will continue running after deployment unless manually destroyed
- Consider setting up automated cleanup or monitoring for cost management

