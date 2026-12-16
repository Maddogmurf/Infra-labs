# Week 02 - Linux Ubuntu and SSH

## What I built

Installed Ubuntu Server 24.04 on a VirtualBox VM and connected to it via SSH from my host macine.

## Virtual Machine Server Specs
-  Ram 4096
-  Disk 20 GB
-  OS: Ubuntu Server 24.04
-  Network Bridged Adapter
-  Username ubuntu-lab
-  host name "labuser"

  ## Server IP Address

  - IP 192.168.0.164

## Commands I ran

Updating the server
```

sudo apt update
sudo apt upgrade
```
check disk space
```
df -h
```

check memory use
```
free -h
```
Connect via SSH
```
ssh labuser@192.168.0.164
```

## Observations
1. The server has 15 GB free space after Install
2. RAM usage was at 500 MB at idle
3. The SSH was instant after first connection was established
4. SSH has remembered th VM as trusted connection after confirming first connect

##Session checklist
- [x] Ubuntu server installed
- [x] SSH access confirmed

## Problems

See 'troubleshooting.md' for the first issue and resolutions


