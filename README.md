# Home NAS Documentation

Documentation for my Synology NAS: hardware, network layout,
accounts and permissions, services, backups, and troubleshooting.
Sensitive details are intentionally omitted.

## Overview

  **Purpose:** File storage, backups, media server, DNS and VPN
  
  **Last updated:** 12/30/26
  
  ![Network diagram](images/network-diagram.png)

## Hardware & Software

  **Model:** Synology DS423+
  
  **DSM version:** DSM 7.4.1-90080 Update 2
  
  **Drives / RAID:** x1 Seagate IronWolf 10 TB Hard Drive
  
  **Volumes:** A single volume used for mass storage

## Network

  **LAN:** Static IP - 10.0.0.131
  
  **Remote access:** Tailscale (Tailnet only, no port forwarding)
  
  **DNS:** Pi-hole for LAN DNS, Tailscale MagicDNS for Tailnet names
  
  **SSH:** Disabled

## Accounts & Permissions
  
  | Account | Purpose | Access |
  |---|---|---|
  | Billy | Administrator account | Full R/W |
  | File-storage | Windows mapped drives | storage-pool R/W, jellyfin R/W |
  | Media | Jellyfin service sign-in | jellyfin read-only, docker R/W |
  | Drive | Synology Drive service | homes R/W |
  | Backup | Backup services sign-in | None |

## Shared Folders

  | Share | Purpose | Who has access | Mapped as |
  |---|---|---|---|
  | storage-pool | General files | Billy R/W, File-storage R/W | NAS Storage (Z:) |
  | jellyfin | Media library | Billy R/W, File-storage R/W, Media read-only | Jellyfin (Y:) |
  | homes | Synology Drive cloud | Billy R/W, Drive R/W | N/A |
  | backups | System backups | Billy R/W | N/A |
  | docker | Docker files | Billy R/W, Media R/W | N/A |

## Services & Containers

### Glance

 - **What it does:** Dashboard for service status, Pi-hole stats, NAS resource use and release notices
 - **Compose file:** `volume1/docker/glance/docker-compose.yml`; [YAML config](files/glance-config.yaml)
 - **Runs in:** Container Manager, compose project `glance`
 - **Image:** `glanceapp/glance` (no version pinned)
 - **Web page:** port 8080, plain HTTP, on the LAN or over Tailscale
 - **Pi-hole widget password:** passed in as PIHOLE_PASSWORD (kept out of the repo)

 **Paths:**

 | NAS path | 	Container path |	Purpose |
 |---|---|---|
 | `/volume1/docker/glance/config` |	`/app/config`	| glance.yml dashboard config |

 **Update steps:** back up the config folder, stop the project, pull the new image, start it, confirm the page loads

 **Known issues:** weather widget times out
 
### Jellyfin

  - **What it does:** Media server
  - **Compose file:** `volume1/docker/jellyfin/compose.yaml`; [YAML config](files/jellyfin-config.yaml)
  - **Image:** `jellyfin/jellyfin:12.4`
  - **Version (checked Dec 2026):** Server 12.4, Web 12.4, Build 12.4
  - **Runs in:** Container Manager, compose project `jellyfin`
  - **Runs as:** UID 1030, GID 100 (`jellyfin`, in the `users` group)
  
  **Paths:**
  
  | NAS path | Container path | Purpose |
  |---|---|---|
  | `/volume1/docker/jellyfin/config` | `/config` | Settings and database |
  | `/volume1/docker/jellyfin/cache` | `/cache` | Cache and transcode temp files |
  | `/volume1/jellyfin` | `/media` (read-only) | Media library |

  **Update steps:** back up the config folder, stop the project, pull the new image, start it, verify the library loads
  
  **Known issues:** none so far

### Pi-hole

  - **What it does:** Network-wide DNS filtering / ad blocking
  - **Compose file:** `volume1/docker/pihole/compose.yaml`; [YAML config](files/pihole-config.yaml)
  - **Runs in:** Container Manager, compose project `pihole` 
  - **Image:** `pihole/pihole:2026.11.0`
  - **Versions (checked Dec 2026):** Core v6.6, FTL v6.9, Web v6.6.1
  - **Networking:** host mode; DNS on port 53 at 10.0.0.131
  - **Web admin:** http://10.0.0.131:8081 (moved from the default port via `FTLCONF_webserver_port`)
  - **DNS listening mode:** `all` (accepts queries on all interfaces); safe here because DNS is not exposed to the internet
  - **Admin password:** set via `FTLCONF_webserver_api_password` (kept out of the repo)
  - **Clients using it:** Tailscale DNS / 2 PCs / Several IoT devices

  **Paths:**

  | NAS path | Container path | Purpose |
  |---|---|---|
  | `/volume1/docker/pihole/etc-pihole` | `/etc/pihole` | Settings, blocklists, query database |
  
  **Update steps:** back up the config folder, stop the project, pull the new image, start it, confirm DNS resolves and the admin page loads
  
  **Known issues:** none so far

## Backups

  **What is backed up:**
    
  | Active Backup | Snapshot Replication | Hyper Backup |
  |---|---|---|
  | Desktops 1 & 2 | All shared folders under Volume 1 | Specific shared folders - backups, docker, homes & storage-pool |
  
  **Where it goes:**
    
  | Active Backup | Snapshot Replication | Hyper Backup |
  |---|---|---|
  | `/backups` | `/foldername/#snapshot` | Synology C2 Storage |
  
  
  **Schedule:**
  
  | Active Backup | Snapshot Replication | Hyper Backup |
  |---|---|---|
  | Desktop 1 - everyday at 3:00 PM EST | Everyday at 7:00 PM EST | Everyday at 9:00 PM EST |
  | Desktop 2 - everyday at 5:00 PM EST | 
  
  **Restore steps:**
  
  | PC, individual files | PC, full device | NAS, deleted or changed files | NAS, failure or loss |
  |---|---|---|---|
  | Open Active Backup for Business Portal, pick the PC and backup version, then restore or download the files. | Boot the PC from a Synology recovery USB (made with Synology Recovery Media       Creator), connect to the NAS, then pick the device and version. | Copy them from the shared folder's #snapshot folder, or go to Snapshot Replication > Recovery to roll back the whole folder.    | Install DSM and Hyper Backup, choose Restore from an existing task, sign in to Synology C2, and select the version. Have the encryption password or key ready if the backup is encrypted. |
  
  **DSM configuration backup:** Automatic backup to Synology Account, plus a manual .dss export (Control Panel > Update & Restore > Configuration Backup) after major changes, stored somewhere     off the NAS

## Maintenance

  **DSM and package updates:** Auto-update all packages to important versions
  
  **Drive health checks:** S.M.A.R.T. test weekly, extended test monthly, and data scrubbing quarterly.
  
  **Tailscale updates:** Automatic updates @ 1:00 PM using Task Scheduler script as root > tailscale update --yes

## Troubleshooting Log
  
### Windows error 1219 when mapping a second share (Dec 2026):

  - **Status:** Resolved.
  - **Symptom:** Windows returned error 1219 when mapping the jellyfin share alongside storage-pool.
  - **Cause:** Windows doesn't allow one user to connect to the same server name with more than one set of credentials.
  - **Resolution:** Mapped both shares through the same LAN address (\\10.0.0.131\storage-pool and \\10.0.0.131\jellyfin), signed in with the same account, File-storage.

### "Not accessible / no permission" when mapping the Jellyfin share (Dec 2026):

  - **Status:** Resolved.
  - **Symptom:** Mapping \\10.0.0.131\jellyfin as Media failed, while connecting through the NAS's Tailscale IP worked without a login prompt.
  - **Likely cause (unconfirmed):** Windows treats the two addresses as separate servers, so it may have been reusing a different saved login for each.
  - **Resolution:** Used File-storage for the Windows drive mappings and kept Media for the container only, rather than creating another account.

### DNS timeouts and "server not found" while Hyper Backup was running (Dec 2026):

  - **Status:** Temporarily fixed.
  - **Symptoms:** Internet slowed to a crawl during the backup. After configuration changes, including a backup speed limit, Firefox showed "server not found" or loaded pages very slowly.
  - **Likely cause:** Disk utilization hit 100% during the backup (memory was at 73%), which appears to stall Pi-hole. Tailscale DNS depends on Pi-hole, so lookups failed on the PC.
  - **Workaround:** tailscale set --accept-dns=false, then ipconfig /flushdns. This bypasses Pi-hole on that PC. Undo with tailscale set --accept-dns=true.
  - **To do:** Move Pi-hole to a Raspberry Pi, so the DNS isn't taken down by the NAS job.

### Glance weather widget timing out (Dec 2026):

 - **Status:** Unresolved; widget removed for now.
 - **Symptoms:** "context deadline exceeded" when requesting the forecast from api.open-meteo.com.
 - **Checked:** The releases widget loaded, Pi-hole was not blocking Open-Meteo, and the forecast URL loaded instantly in a PC browser. Host networking did not fix it.
 - **Cause:** Unknown.
