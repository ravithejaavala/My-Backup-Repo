# Netmaker / WireGuard MCP Server

This MCP server provides management and monitoring tools for Netmaker and WireGuard VPN networks.

## Available Tools:
- : List all WireGuard virtual networks configured in Netmaker.
- : Inspect configuration of a specific network (CIDR, MTU, Keepalive).
- : Create a new WireGuard virtual network (e.g. 10.50.0.0/24).
- : Delete a network.
- : List enrolled nodes/gateways in a network.
- : Inspect node details.
- : Promote a node to act as an Ingress Gateway for external WireGuard clients.
- : Demote an Ingress Gateway.
- : Configure a node as an Egress Gateway to route specific subnets (Dev, QA, UAT).
- : Remove Egress Gateway routing.
- : List external WireGuard client profiles (developers, QA, ops).
- : Create an external client attached to an Ingress Gateway.
- : Retrieve WireGuard client .conf file content.
- : Revoke an external WireGuard client.
- : List enrollment access keys.
- : Create a new enrollment access key for joining nodes.
- : Direct access to any Netmaker REST API endpoint.
