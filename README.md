
![GarrFlix Linux Media Server](garrflix-banner.png)

# GarrFlix | Linux Media Server

## Project Overview

GarrFlix is a self-hosted media streaming server deployed in a Linux virtualized environment using Jellyfin and Podman.

This project demonstrates practical Linux system administration, container lifecycle management, network troubleshooting, incident resolution, and automated service recovery.

## Technologies Used

| Technology | Purpose |
|---|---|
| Linux | Server operating system |
| VirtualBox | Virtualization platform |
| Podman | Container management |
| Jellyfin | Media streaming application |
| systemd | Automated service startup |
| TCP/IP | Network communication |
| Bash | Command-line administration |

## Infrastructure Architecture

```mermaid
flowchart TD
    A[Windows Client Browser] -->|HTTP - TCP 8096| B[Linux VM - linux-lab01]
    B --> C[Podman Container]
    C --> D[Jellyfin - GarrFlix]
    E[systemd User Manager] --> F[Podman Restart Service]
    F --> C
    G[User Lingering] --> E
```

## Project Objectives

- Deploy a containerized media streaming application.
- Manage application availability through the Linux CLI.
- Investigate network and application connectivity issues.
- Configure automated container startup.
- Validate service availability following a system restart.

## Incident Management

### INC-0001 - Application Connectivity Failure

**Date:** December 13, 2026

**Status:** Resolved

### Reported Issue

The GarrFlix media server became inaccessible through the client browser, returning a connection refused error.

### Investigation

Examined TCP listening ports:

```bash
sudo ss -tlpn
```

Identified that:

- Cockpit remained accessible on TCP port 9090.
- Jellyfin's TCP port 8096 was not listening.
- The issue was isolated to the application rather than a complete server outage.

### Resolution

Restored the Jellyfin container:

```bash
podman start jellyfin
```

Verified the listening port:

```bash
sudo ss -tlpn | grep 8096
```

Confirmed successful application access through the client browser.

## Change Management

### CHG-0001 - Automated Container Startup

**Status:** Successfully implemented and validated

### Objective

Eliminate the requirement to manually start the Jellyfin container following an operating system restart.

### Implementation

Configure the container restart policy:

```bash
podman update --restart=always jellyfin
```

Enable the user-level Podman restart service:

```bash
systemctl --user enable podman-restart.service
```

Configure user lingering:

```bash
sudo loginctl enable-linger dgarr
```

### Configuration Verification

```bash
podman inspect jellyfin | grep -A 5 RestartPolicy
```

```bash
systemctl --user status podman-restart.service
```

### Unattended Startup Validation

Restarted the Linux environment and successfully accessed GarrFlix through the client browser without logging into the Linux host or manually starting the container.

## Validation Results

| Test | Result |
|---|---|
| Container restoration | PASS |
| TCP port 8096 availability | PASS |
| Browser connectivity | PASS |
| Container restart policy | PASS |
| Automatic startup | PASS |
| Startup without user login | PASS |

## Skills Demonstrated

- Linux system administration
- Container lifecycle management
- TCP socket diagnostics
- Network troubleshooting
- Systemd service management
- Incident management
- Change management
- Automated service recovery
- Infrastructure documentation

## Lessons Learned

- An unavailable application does not necessarily indicate a network outage.
- Comparing operational services helps isolate connectivity issues.
- TCP and UDP socket diagnostics serve different purposes.
- Enabling Podman alone does not guarantee automatic container startup.
- User-level services and lingering support unattended container startup.
- Configuration changes should be validated through functional testing.

## Future Enhancements

- Automated health checks
- Infrastructure monitoring
- Scheduled configuration backups
- Centralized logging
- HTTPS configuration
- Resource utilization monitoring



## Technical Evidence

### GarrFlix Application Dashboard

Successful browser access to the self-hosted Jellyfin media server.

![GarrFlix Dashboard](garrflix-dashboard.png)

### TCP Port Validation

Verified that TCP port 8096 is listening following container recovery.

![TCP Port Validation](tcp-port-validation.png)

### Automated Service Startup

Verified that the Podman restart service is enabled and successfully executed following system startup with an exit status of 0/SUCCESS.

![Systemd Startup Validation](systemd-startup.png)

## Author

Derrick Garr

Linux & Infrastructure Administration Portfolio

