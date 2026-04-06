# YUM Configuration Guide — Red Hat Linux (RHEL ISO as Local Repository)

This guide walks you through mounting a RHEL ISO, copying AppStream and BaseOS
content to a custom directory, creating repodata, and configuring YUM to use
your custom local repository.

---

## Prerequisites

- A RHEL ISO file (e.g., `rhel-9.x-x86_64-dvd.iso`)
- Root or sudo privileges
- `createrepo_c` package (installed in a later step)

---

## Step 1 — Mount the RHEL ISO File

### 1.1 Create a mount point directory

```bash
sudo mkdir -p /mnt/rhel-iso
```

### 1.2 Mount the ISO

```bash
sudo mount -o loop /path/to/rhel-9.x-x86_64-dvd.iso /mnt/rhel-iso
```

> Replace `/path/to/rhel-9.x-x86_64-dvd.iso` with the actual path of your ISO.

### 1.3 Verify the mount path and view directory structure

```bash
df -h | grep rhel-iso
```

```bash
ls /mnt/rhel-iso
```

Expected output inside the ISO:

```
AppStream/
BaseOS/
EFI/
images/
isolinux/
media.repo
TRANS.TBL
```

---

## Step 2 — Create the Custom Packages Directory

```bash
sudo mkdir -p /software/packages/AppStream
sudo mkdir -p /software/packages/BaseOS
```

---

## Step 3 — Copy AppStream and BaseOS Content

### 3.1 Copy AppStream (all files and subdirectories)

```bash
sudo cp -rp /mnt/rhel-iso/AppStream/. /software/packages/AppStream/
```

### 3.2 Copy BaseOS (all files and subdirectories)

```bash
sudo cp -rp /mnt/rhel-iso/BaseOS/. /software/packages/BaseOS/
```

> The `-p` flag preserves file permissions and timestamps.
> This copy may take several minutes depending on ISO size (~8–10 GB total).

### 3.3 Verify the copy

```bash
ls /software/packages/AppStream/
ls /software/packages/BaseOS/
```

Both directories should contain a `Packages/` folder and a `repodata/` folder
copied from the ISO. You will regenerate `repodata` in the next step.

---

## Step 4 — Install `createrepo_c` (Required to Build Repodata)

The `createrepo_c` tool generates the repository metadata (repodata/database)
that YUM/DNF needs to resolve and install packages.

### 4.1 First, temporarily use the ISO itself to install `createrepo_c`

Create a temporary repo file to bootstrap from the mounted ISO:

```bash
sudo tee /etc/yum.repos.d/rhel-iso-temp.repo > /dev/null <<EOF
[rhel-baseos-temp]
name=RHEL BaseOS Temp (ISO)
baseurl=file:///mnt/rhel-iso/BaseOS
enabled=1
gpgcheck=0

[rhel-appstream-temp]
name=RHEL AppStream Temp (ISO)
baseurl=file:///mnt/rhel-iso/AppStream
enabled=1
gpgcheck=0
EOF
```

### 4.2 Install `createrepo_c`

```bash
sudo dnf install -y createrepo_c
```

---

## Step 5 — Create Repodata (Repository Database)

Run `createrepo_c` against both directories to generate fresh metadata:

### 5.1 Generate repodata for BaseOS

```bash
sudo createrepo_c /software/packages/BaseOS/
```

### 5.2 Generate repodata for AppStream

```bash
sudo createrepo_c /software/packages/AppStream/
```

Expected output for each:

```
Directory walk started
Directory walk done - N packages
Temporary output repo path: /software/packages/BaseOS/.repodata/
Preparing sqlite DBs
Pool started (with X workers)
Pool finished
```

> If the directory already contains a `repodata/` folder copied from the ISO,
> `createrepo_c` will overwrite it with a freshly generated one.

---

## Step 6 — Configure YUM / DNF to Use the Custom Repository

### 6.1 Remove the temporary repo file (if created in Step 4.1)

```bash
sudo rm -f /etc/yum.repos.d/rhel-iso-temp.repo
```

### 6.2 Create the permanent custom repo file

```bash
sudo tee /etc/yum.repos.d/rhel-local-custom.repo > /dev/null <<EOF
[rhel-local-baseos]
name=RHEL Local BaseOS - Custom
baseurl=file:///software/packages/BaseOS
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

[rhel-local-appstream]
name=RHEL Local AppStream - Custom
baseurl=file:///software/packages/AppStream
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
EOF
```

> If you don't have the GPG key or want to skip signature verification during
> testing, set `gpgcheck=0` temporarily.

---

## Step 7 — Clean Cache and Test the Repository

### 7.1 Clean the existing DNF/YUM cache

```bash
sudo dnf clean all
```

### 7.2 Rebuild cache from your new custom repos

```bash
sudo dnf makecache
```

### 7.3 List all enabled repositories

```bash
sudo dnf repolist
```

You should see your two custom repos listed:

```
repo id                    repo name
rhel-local-baseos          RHEL Local BaseOS - Custom
rhel-local-appstream       RHEL Local AppStream - Custom
```

### 7.4 Test by installing a package

```bash
sudo dnf install -y vim
```

---

## Step 8 — (Optional) Make the ISO Mount Persistent After Reboot

To auto-mount the ISO on boot (if you still need the original mount):

```bash
echo "/path/to/rhel-9.x-x86_64-dvd.iso  /mnt/rhel-iso  iso9660  loop,ro  0 0" | sudo tee -a /etc/fstab
```

> Since you have already copied content to `/software/packages/`, the ISO
> mount is not required after copying. The custom repo is fully self-contained.

---

## Directory Layout Summary

```
/software/packages/
├── AppStream/
│   ├── Packages/          ← RPM packages
│   └── repodata/          ← Generated metadata (xml, sqlite)
└── BaseOS/
    ├── Packages/          ← RPM packages
    └── repodata/          ← Generated metadata (xml, sqlite)
```

---

## Quick Reference — All Commands in Order

```bash
# 1. Mount ISO
sudo mkdir -p /mnt/rhel-iso
sudo mount -o loop /path/to/rhel-9.x-x86_64-dvd.iso /mnt/rhel-iso

# 2. Create destination directories
sudo mkdir -p /software/packages/AppStream
sudo mkdir -p /software/packages/BaseOS

# 3. Copy content
sudo cp -rp /mnt/rhel-iso/AppStream/. /software/packages/AppStream/
sudo cp -rp /mnt/rhel-iso/BaseOS/.    /software/packages/BaseOS/

# 4. Bootstrap createrepo_c from ISO and install it
sudo tee /etc/yum.repos.d/rhel-iso-temp.repo > /dev/null <<EOF
[rhel-baseos-temp]
name=RHEL BaseOS Temp
baseurl=file:///mnt/rhel-iso/BaseOS
enabled=1
gpgcheck=0

[rhel-appstream-temp]
name=RHEL AppStream Temp
baseurl=file:///mnt/rhel-iso/AppStream
enabled=1
gpgcheck=0
EOF
sudo dnf install -y createrepo_c

# 5. Generate repodata
sudo createrepo_c /software/packages/BaseOS/
sudo createrepo_c /software/packages/AppStream/

# 6. Create permanent repo config
sudo rm -f /etc/yum.repos.d/rhel-iso-temp.repo
sudo tee /etc/yum.repos.d/rhel-local-custom.repo > /dev/null <<EOF
[rhel-local-baseos]
name=RHEL Local BaseOS - Custom
baseurl=file:///software/packages/BaseOS
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release

[rhel-local-appstream]
name=RHEL Local AppStream - Custom
baseurl=file:///software/packages/AppStream
enabled=1
gpgcheck=1
gpgkey=file:///etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release
EOF

# 7. Verify
sudo dnf clean all
sudo dnf makecache
sudo dnf repolist
```

---

## Troubleshooting

| Problem | Solution |
|---|---|
| `mount: /mnt/rhel-iso: failed to setup loop device` | Run with `sudo`; check ISO path is correct |
| `No match for argument: createrepo_c` | Ensure temp repo file is in place and ISO is still mounted |
| `repodata not found` | Re-run `createrepo_c` on the directory |
| `GPG check failed` | Set `gpgcheck=0` temporarily or import the key with `sudo rpm --import /etc/pki/rpm-gpg/RPM-GPG-KEY-redhat-release` |
| `dnf repolist` shows 0 packages | Verify `baseurl` path exists: `ls /software/packages/BaseOS/repodata/` |
