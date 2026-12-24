# Northstar Operations Guide

## Check Server Status

    systemctl status nginx

## Check Website

    curl -I http://127.0.0.1

## Run Health Check

    sudo /usr/local/sbin/northstar-healthcheck

## Run Backup Manually

    sudo systemctl start northstar-backup.service

## Check Backup Schedule

    systemctl list-timers northstar-backup.timer

## View Backup Logs

    sudo journalctl -u northstar-backup.service

## Verify Backup Integrity

    sudo sha256sum -c /var/backups/northstar/BACKUP_FILENAME.tar.gz.sha256

Replace BACKUP_FILENAME with the actual backup filename.

## Recovery Procedure

Extract the backup into a temporary directory.
Compare the recovered files against the original files.
Restore them only after verifying the recovered files.
