# TrueNAS MCP Server

This MCP server provides management and monitoring tools for TrueNAS SCALE / CORE storage appliances.

## Available Tools:
- `truenas_get_system_info`: Inspect system hardware, CPU model, RAM, serial number, uptime, and OS version.
- `truenas_get_alerts`: Check active system health alerts and hardware warnings.
- `truenas_get_pools`: Check ZFS storage pool health, topology, and disk usage.
- `truenas_get_datasets`: Query ZFS dataset hierarchy, mount paths, quota, and storage consumption.
- `truenas_get_disks`: Inspect physical disk health, models, serial numbers, and SMART status.
- `truenas_get_shares`: Query SMB and NFS network file shares.
- `truenas_get_services`: Check system services (NFS, SMB, SSH, SMART, etc.).
- `truenas_get_vms`: List virtual machines and their operational status.
- `truenas_get_apps`: List SCALE applications and Docker containers.
- `truenas_get_network`: Query network interfaces and IP addresses.
- `truenas_raw_api`: Direct access to any TrueNAS v2.0 REST endpoint.
