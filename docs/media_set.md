# Media Server Containers with TrueNAS NFS Storage

When it comes to setting up my Proxmox server with a bunch of media containers, although things are isolated, passing storage paths can be quite the faff. This guide covers sharing TrueNAS storage with each container, avoiding permission problems, persisting mounts across reboots, and inspecting or removing mounts.

## Layout

| Item                | Value                                                              |
| ------------------- | ------------------------------------------------------------------ |
| TrueNAS VM          | `192.168.6.21` (drive passed through to the VM)                    |
| Pool paths          | `/mnt/testpool/media/tv`, `/mnt/testpool/media/movies`, `/mnt/testpool/downloads` (note: downloads is **not** under `media`) |
| Containers          | Prowlarr, Sonarr, Radarr, Jellyfin, Seerr (Proxmox community-scripts LXCs) |
| Mount point (everywhere) | `/mnt/tv`, `/mnt/movies`, `/mnt/downloads`                    |

Use the **same mount paths in every container**. Sonarr/Radarr hand paths to the download client and Jellyfin, so a path that differs between containers breaks imports.

## Recommended approach: mount on the Proxmox host, bind-mount into containers

The community-scripts LXCs are **unprivileged** by default, and an unprivileged LXC cannot mount NFS itself. Mounting inside the container will fail with `mount: permission denied`. Instead:

1. Mount the NFS shares **once on the Proxmox host**.
2. Bind-mount those host directories into each container.

Every container then shares one set of mounts, and there is one fstab to maintain.

> Alternative: a *privileged* container with the `nfs=1` feature can mount NFS itself. It is less isolated, and each container needs its own fstab, so it isn't recommended.

## 1. TrueNAS: datasets, user and NFS shares

The aim is that **every NFS client is mapped to one user**. This removes UID/GID mismatches between the containers, because unprivileged LXCs shift UIDs by 100000 on the host.

1. **Create a user and group**: Credentials > Local Users and Local Groups. Create group `media` (GID `3000`) and user `media` (UID `3000`, no login, no password).
2. **Create datasets** `media/tv` and `media/movies` under `testpool`, plus `downloads` directly under `testpool` (this matches your existing exports). Use the `Generic` preset.
3. **Set the dataset permissions**: Datasets > select dataset > Permissions > Edit.
   - Owner user and group: `media` / `media`
   - Apply to children: yes
   - Mode: `775` (or the `POSIX_OPEN` preset if it uses ACLs)
4. **Create one NFS share per dataset**: Shares > Unix (NFS) Shares > Add. Under Advanced Options:
   - Path: `/mnt/testpool/media/tv` (repeat for `movies`, and `/mnt/testpool/downloads` for downloads)
   - Networks (or Hosts): the Proxmox host IP or your LAN subnet only. Don't leave it open.
   - **Mapall User: `media`, Mapall Group: `media`**
5. Make sure the **NFS service** is running and set to start automatically: System > Services > NFS.

If your folders are plain directories in one dataset rather than separate datasets, a single share on `/mnt/testpool/media` is enough. You then mount the subfolders from that share.

## 2. Proxmox host: mount and persist

**Where to run these commands:** on the Proxmox host itself, not inside a container or the TrueNAS VM. Open the Proxmox web UI, select your **node** (the server name under Datacenter), and click **Shell**. SSH to the host as `root` also works. All commands in this section run as `root`.

### Fast path: one copy-and-paste script

This does all of Steps 1 to 5 below in one go: installs the client, checks the exports, creates the directories, makes them immutable, adds the fstab entries, mounts and tests. It is safe to re-run (it won't duplicate fstab lines). It stops without changing anything if a mount is busy.

Run it on the Proxmox host. Do the TrueNAS setup in section 1 first.

```bash
bash <<'SCRIPT'
set -euo pipefail

NAS=192.168.6.21
OPTS="rw,hard,_netdev,nofail,x-systemd.automount,x-systemd.mount-timeout=30"
# export-path:local-mount-point
SHARES=(
  "/mnt/testpool/media/tv:/mnt/tv"
  "/mnt/testpool/media/movies:/mnt/movies"
  "/mnt/testpool/downloads:/mnt/downloads"
)

echo "== Installing NFS client"
apt-get install -y nfs-common >/dev/null

echo "== Checking TrueNAS exports"
EXPORTS=$(showmount -e "$NAS")
for s in "${SHARES[@]}"; do
  grep -q "^${s%%:*} " <<<"$EXPORTS" || { echo "ERROR: ${s%%:*} is not exported by $NAS"; exit 1; }
done

[ -f /etc/fstab.bak ] || cp /etc/fstab /etc/fstab.bak

for s in "${SHARES[@]}"; do
  src="${s%%:*}"; mnt="${s##*:}"
  echo "== $mnt"
  mkdir -p "$mnt"
  # unmount first, otherwise chattr would hit the NAS directory instead of the empty local one
  while mountpoint -q "$mnt"; do umount "$mnt" || break; done
  mountpoint -q "$mnt" && { echo "ERROR: $mnt is busy (stop containers using it, then re-run)"; exit 1; }
  chattr +i "$mnt"
  grep -qsF "$NAS:$src $mnt " /etc/fstab || echo "$NAS:$src $mnt nfs $OPTS 0 0" >> /etc/fstab
done

systemctl daemon-reload
mount -a

echo "== Results"
for s in "${SHARES[@]}"; do
  mnt="${s##*:}"
  ls "$mnt" >/dev/null                       # triggers the automount
  if touch "$mnt/.write-test" 2>/dev/null && rm "$mnt/.write-test"; then
    echo "OK    $mnt (mounted, writable)"
  else
    echo "WARN  $mnt (mounted but not writable: check TrueNAS Mapall and dataset ownership)"
  fi
done
findmnt -t nfs,nfs4
SCRIPT
```

If you want to understand or run it manually, the same steps follow.

### Step 1: Install the NFS client and confirm TrueNAS is reachable

```bash
apt install -y nfs-common        # usually already present on Proxmox
showmount -e 192.168.6.21        # must list the three exports: media/tv, media/movies and downloads
```

If `showmount` shows nothing or errors, fix TrueNAS first (service running, host allowed on each share). Don't continue until it lists the exports.

### Step 2: Create the mount point directories on the host

```bash
mkdir -p /mnt/tv /mnt/movies /mnt/downloads
```

### Step 3: Protect the empty mount points

If an NFS mount is down, apps would silently write into the host's local disk. Make the bare directories immutable so writes fail instead. Do this *before* mounting. The flag applies to the empty directory underneath, not to the NAS.

```bash
chattr +i /mnt/tv /mnt/movies /mnt/downloads
```

### Step 4: Mount by hand and test (not yet persistent)

Each share has its **own** path:

```bash
mount -t nfs 192.168.6.21:/mnt/testpool/media/tv        /mnt/tv
mount -t nfs 192.168.6.21:/mnt/testpool/media/movies    /mnt/movies
mount -t nfs 192.168.6.21:/mnt/testpool/downloads       /mnt/downloads

df -h /mnt/tv /mnt/movies /mnt/downloads     # Filesystem column should start with 192.168.6.21:
touch /mnt/tv/.write-test && rm /mnt/tv/.write-test && echo "write OK"
```

If the mount or write fails, see the troubleshooting table in section 4. Once it works, unmount before making it persistent so you can prove the fstab entries work on their own:

```bash
umount /mnt/tv /mnt/movies /mnt/downloads
```

### Step 5: Persist across reboots (`/etc/fstab`)

Copy and paste this whole block into the host shell:

```bash
cp /etc/fstab /etc/fstab.bak
cat << 'EOF' >> /etc/fstab
192.168.6.21:/mnt/testpool/media/tv     /mnt/tv        nfs rw,hard,_netdev,nofail,x-systemd.automount,x-systemd.mount-timeout=30 0 0
192.168.6.21:/mnt/testpool/media/movies /mnt/movies    nfs rw,hard,_netdev,nofail,x-systemd.automount,x-systemd.mount-timeout=30 0 0
192.168.6.21:/mnt/testpool/downloads    /mnt/downloads nfs rw,hard,_netdev,nofail,x-systemd.automount,x-systemd.mount-timeout=30 0 0
EOF
systemctl daemon-reload
mount -a
ls /mnt/tv /mnt/movies /mnt/downloads
findmnt -t nfs,nfs4
```

What it does: backs up fstab, appends the three entries, reloads systemd, mounts everything, then touches each mount point (automount mounts lazily, so they may not show in `findmnt` until accessed). You should see three NFS entries.

- **Run it once.** Running it twice adds duplicate lines. Check with `grep nfs /etc/fstab`.
- **Check syntax** (optional): `findmnt --verify`.
- **Already mounted by hand:** `mount -a` skips mounts that are already active. To test an entry from scratch, `umount /mnt/tv` first, then run `mount -a`.
- **Roll back:** `cp /etc/fstab.bak /etc/fstab && systemctl daemon-reload`.

When this works, continue to section 3 to pass the mounts into the containers.

Option meanings:

| Option                         | Why                                                                 |
| ------------------------------ | ------------------------------------------------------------------- |
| `_netdev`                      | Wait for the network before mounting                                |
| `nofail`                       | Don't drop the host into emergency mode if TrueNAS is unreachable   |
| `x-systemd.automount`          | Mount on first access, not at boot. This matters because **TrueNAS is a VM on this same host and isn't up yet when fstab is processed** |
| `x-systemd.mount-timeout=30`   | Don't hang boot waiting on an absent server                         |
| `hard`                         | Retry forever instead of returning I/O errors that can corrupt downloads |

### Boot order (TrueNAS must start before the containers)

In the Proxmox UI, set each guest's **Options > Start at boot = yes** and **Start/Shutdown order**:

| Guest            | Order | Up delay |
| ---------------- | ----- | -------- |
| TrueNAS VM       | 1     | 90s (time for the pool and NFS service to come up) |
| All media LXCs   | 2+    | 0        |

Or by CLI (replace the IDs):

```bash
qm set <truenas-vmid> --onboot 1 --startup order=1,up=90
pct set <ctid>        --onboot 1 --startup order=2
```

## 3. Bind-mount into each container

Run on the Proxmox host for each container (Prowlarr needs none of these unless you want it to see the paths):

```bash
pct set <ctid> -mp0 /mnt/tv,mp=/mnt/tv
pct set <ctid> -mp1 /mnt/movies,mp=/mnt/movies
pct set <ctid> -mp2 /mnt/downloads,mp=/mnt/downloads
pct reboot <ctid>
```

Which containers need which mounts:

| Container | tv | movies | downloads |
| --------- | -- | ------ | --------- |
| Sonarr    | rw |        | rw        |
| Radarr    |    | rw     | rw        |
| Jellyfin  | ro |  ro    |           |
| Prowlarr / Seerr | none | none | none |

(For read-only, add `,ro=1`: `pct set <ctid> -mp0 /mnt/tv,mp=/mnt/tv,ro=1`.)

Because of the TrueNAS **Mapall** setting, files will show as `nobody:nogroup` inside unprivileged containers. That is expected and harmless: writes succeed because TrueNAS maps every client to `media`.

> **Hardlinks tip:** Sonarr/Radarr can only hardlink (instead of copy) when the download and library folders are on the *same* mount. With separate shares, imports will copy and use double the space until the seed ends. If that matters, use one share (e.g. `/mnt/testpool/media`, with `downloads` moved inside it) mounted at `/mnt/media` with `tv`, `movies` and `downloads` as subfolders.

## 4. Permissions: avoiding and fixing problems

### Quick test

```bash
# inside the container (from the host: pct exec <ctid> -- <command>)
touch /mnt/tv/.write-test && echo OK && rm /mnt/tv/.write-test

# which user does the app run as? (the helper scripts often run it as root)
ps -eo user,comm | grep -iE 'sonarr|radarr|jellyfin'
```

### Common symptoms and fixes

| Symptom                                                    | Cause / fix                                                                 |
| ---------------------------------------------------------- | --------------------------------------------------------------------------- |
| `Permission denied` writing from an *arr app               | Mapall user/group not set on the share, or dataset not owned by `media`. Fix in TrueNAS (below). |
| Can read but not write                                     | Share is marked read-only, or the bind mount has `ro=1`.                    |
| `mount.nfs: access denied by server`                       | Host IP not in the share's Networks/Hosts list.                             |
| `mount.nfs: Connection refused` / timeout                  | NFS service not running on TrueNAS, or the TrueNAS VM isn't up yet.         |
| `Stale file handle`                                        | Dataset or share was recreated. `umount -f` (or `-l`) and remount.          |
| Files written locally on the host instead of the NAS       | The mount was down. Use `chattr +i` on the mount points, as above.          |
| Folder is empty inside the container                       | The host mount isn't active. Check `findmnt` on the host, then restart the container. |
| Jellyfin can't see new media                               | Mapall group needs read access. Dataset mode should be `775` or `755`.      |

### Fixing permissions in TrueNAS

Preferred: use the UI (Datasets > Permissions > Edit, tick *Apply permissions recursively*). From the TrueNAS shell, the equivalent is:

```bash
chown -R media:media /mnt/testpool/media /mnt/testpool/downloads
chmod -R 775 /mnt/testpool/media /mnt/testpool/downloads
```

If the dataset uses NFSv4/SMB ACLs rather than POSIX permissions, `chmod` may be overridden. Use the UI permissions editor with the `POSIX_OPEN` preset or edit the ACL there instead.

After any share change, re-check from the host:

```bash
umount /mnt/tv && mount /mnt/tv
```

## 5. Investigating mounts

On the Proxmox host:

```bash
findmnt -t nfs,nfs4                     # all NFS mounts, with options
findmnt /mnt/tv                         # one mount
mount | grep nfs                        # raw mount table
df -h /mnt/tv /mnt/movies /mnt/downloads   # is it the NAS or the local disk?
nfsstat -m                              # mount options actually in use
showmount -e 192.168.6.21               # exports the server offers
rpcinfo -p 192.168.6.21                 # is NFS reachable?
findmnt --verify                        # sanity check /etc/fstab syntax
ls -ln /mnt/tv                          # numeric UID/GID of files
systemctl list-units '*.mount' '*.automount' | grep mnt
journalctl -u mnt-tv.mount -b           # mount log for this boot
journalctl -b | grep -i nfs             # general NFS errors
```

Check the container side:

```bash
pct config <ctid> | grep ^mp            # mount points configured for the container
pct exec <ctid> -- df -h /mnt/tv        # confirms the NAS is visible inside
pct exec <ctid> -- ls -ln /mnt/tv
```

`df` should show `192.168.6.21:/mnt/testpool/...` as the filesystem. If it shows `/dev/mapper/...` or `rpool`, you're looking at local disk, not the NAS.

## 6. Removing or changing mounts

```bash
# 1. Stop anything using it
fuser -vm /mnt/tv                       # or: lsof +f -- /mnt/tv
pct stop <ctid>                         # if a container is holding it

# 2. Unmount (escalate only if needed)
umount /mnt/tv
umount -f /mnt/tv                       # force, if the server is unreachable
umount -l /mnt/tv                       # lazy, last resort

# 3. Remove it from fstab
sed -i.bak '\#/mnt/tv #d' /etc/fstab    # deletes the line, keeps /etc/fstab.bak
systemctl daemon-reload

# 4. Remove it from a container
pct set <ctid> -delete mp0

# 5. Remove the empty directory (undo the immutable flag first)
chattr -i /mnt/tv
rmdir /mnt/tv
```

Stop the automount unit as well if you only want to disable a mount temporarily:

```bash
systemctl stop mnt-tv.automount mnt-tv.mount
```

## 7. Verify after a reboot

```bash
reboot
# once back up:
findmnt -t nfs,nfs4
df -h /mnt/tv /mnt/movies /mnt/downloads
pct list
pct exec <ctid> -- touch /mnt/tv/.write-test
pct exec <ctid> -- rm /mnt/tv/.write-test
```

If a container started before the NAS was ready, the mounts will look empty. Restart the container with `pct reboot <ctid>`, then raise the TrueNAS startup delay.
