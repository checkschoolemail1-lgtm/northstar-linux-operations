# Northstar Linux Operations Server

A Linux server administration project built using Ubuntu WSL2 and Nginx.

The project deploys an internal IT operations portal and implements
server configuration, file permissions, logging, automated backups,
backup verification, and health monitoring.

## Technologies

- Ubuntu Linux (WSL2)
- Nginx
- Bash
- systemd services and timers
- GNU tar
- SHA-256 checksums
- logrotate
- curl

## Infrastructure

| Component | Configuration |
|---|---|
| Web server | Nginx |
| Protocol | HTTP |
| Port | 80 |
| Website directory | /var/www/northstar |
| Nginx configuration | /etc/nginx/sites-available/northstar |
| Access log | /var/log/nginx/northstar_access.log |
| Error log | /var/log/nginx/northstar_error.log |
| Backup directory | /var/backups/northstar |
| Backup schedule | Daily at 02:00 |
| Backup retention | Approximately 5 days |

## Project Features

### Web Server Deployment
- Installed and deployed Nginx.
- Created a custom internal IT operations portal.
- Configured a dedicated Nginx server block.
- Separated website files from the default document root.

### Linux Permissions
- Inspected Nginx master and worker processes.
- Verified website ownership and permissions.
- Confirmed Nginx can read but cannot modify website files.
- Protected Nginx configuration from ordinary user modification.

### Logging
- Configured dedicated website access and error logs.
- Generated successful and unsuccessful HTTP requests.
- Inspected Nginx log rotation configuration.
- Verified log rotation behavior using logrotate debug mode.

### Backup and Recovery
- Created compressed website and configuration backups.
- Generated SHA-256 checksums.
- Verified backup integrity.
- Extracted backups into a temporary directory.
- Compared restored files against the originals.
- Configured automatic backup cleanup.

### Automation
- Created a Bash backup utility.
- Created a systemd oneshot service.
- Created a daily systemd timer.
- Configured persistent timer behavior.

### Monitoring and Troubleshooting
- Created a server health-check script.
- Monitored Nginx availability.
- Checked HTTP responses.
- Checked backup timer status.
- Verified backup integrity.
- Monitored disk usage.
- Performed a controlled Nginx failure and recovery exercise.

## Repository Structure

```text
northstar-linux-operations/
├── website/
│   └── index.html
├── nginx/
│   └── northstar
├── scripts/
│   ├── northstar-backup
│   └── northstar-healthcheck
├── systemd/
│   ├── northstar-backup.service
│   └── northstar-backup.timer
├── docs/
├── README.md
└── .gitignore
```

## Known Limitations

- Runs locally inside Ubuntu WSL2.
- Automated backups require Ubuntu to be running.
- Backups are stored locally, not off-machine.
- The web portal uses HTTP rather than HTTPS.
- Monitoring does not send external alerts.

## Project Purpose

Demonstrate practical Linux administration through server deployment, configuration, automation, monitoring, troubleshooting, and recovery.
