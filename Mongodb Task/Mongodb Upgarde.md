# MongoDB Upgrade Runbook (RHEL/Rocky 8, RPM/DNF)

Covers: backup, major upgrade (6.0 → 7.0 → 8.0), minor upgrade via RPM,
and replica set rolling upgrade.

> ⚠️ **Never commit passwords or IPs to this repo.** Use the `-p` prompt
> (no password in shell history) and keep credentials in a vault.

---

## Table of Contents
1. [Prerequisites](#1-prerequisites)
2. [Backup](#2-backup)
3. [Configure the repo](#3-configure-the-mongodb-repo)
4. [Major upgrade with DNF](#4-major-upgrade-with-dnf)
5. [Feature Compatibility Version (FCV)](#5-feature-compatibility-version-fcv)
6. [Minor upgrade via RPM](#6-minor-upgrade-via-rpm)
7. [Replica set rolling upgrade](#7-replica-set-rolling-upgrade)
8. [Package reference](#8-package-reference)

---

## 1. Prerequisites

- Upgrade **one major version at a time** (6.0 → 7.0 → 8.0). Do not skip.
- Set FCV to the current version before moving to the next one.
- Take a verified backup first.
- Confirm all nodes are healthy (`rs.status()`).

Connect with a prompted password:

```bash
mongosh -u root -p --authenticationDatabase admin
```

## 2. Backup

```bash
# Prompts for password (nothing stored in shell history)
mongodump -u root -p --authenticationDatabase admin \
  --out=/data/mongodb_backup_16122026
```

## 3. Configure the MongoDB repo

Edit `/etc/yum.repos.d/mongodb-org-8.0.repo`:

```ini
[mongodb-org-8.0]
name=MongoDB Repository
baseurl=https://repo.mongodb.org/yum/redhat/8/mongodb-org/8.0/x86_64/
gpgcheck=1
enabled=1
gpgkey=https://www.mongodb.org/static/pgp/server-8.0.asc
```

> For the intermediate step, use a matching `mongodb-org-7.0.repo`
> (replace `8.0` with `7.0` in name, baseurl and gpgkey).

## 4. Major upgrade with DNF

Stop the service:

```bash
systemctl stop mongod
```

List available versions:

```bash
dnf --disableexcludes=all --disablerepo="*" --enablerepo="mongodb-org-8.0" \
  repoquery mongodb-org\* --show-duplicates
```

Dry run (no changes made):

```bash
dnf --disableexcludes=all --disablerepo="*" --enablerepo="mongodb-org-8.0" \
  upgrade --assumeno mongodb-org\*
```

Upgrade to latest in the repo:

```bash
dnf --disableexcludes=all --disablerepo="*" --enablerepo="mongodb-org-8.0" \
  upgrade -y mongodb-org\*
```

Or upgrade to a **specific version** (example: 8.0.19):

```bash
dnf --disableexcludes=all --disablerepo="*" --enablerepo="mongodb-org-8.0" \
  upgrade \
  mongodb-org-8.0.19 \
  mongodb-org-database-8.0.19 \
  mongodb-org-server-8.0.19 \
  mongodb-org-mongos-8.0.19 \
  mongodb-org-tools-8.0.19 \
  mongodb-org-database-tools-extra-8.0.19
```

Start and verify:

```bash
systemctl start mongod
systemctl status mongod
mongod --version
```

## 5. Feature Compatibility Version (FCV)

Check current FCV:

```javascript
db.adminCommand({ getParameter: 1, featureCompatibilityVersion: 1 });
```

Raise FCV **only after** all nodes run the new binaries and the app is validated:

```javascript
db.adminCommand({
  setFeatureCompatibilityVersion: "8.0",
  confirm: true
});
```

Rollback FCV (before downgrading binaries):

```javascript
db.adminCommand({
  setFeatureCompatibilityVersion: "7.0",
  confirm: true
});
```

## 6. Minor upgrade via RPM

Download all matching RPMs into one directory, then:

```bash
# 1. Test (dry run)
rpm -Uvh --test *.rpm

# 2. Actual upgrade
rpm -Uvh *.rpm
```

## 7. Replica set rolling upgrade

Upgrade **secondaries first, primary last**.

1. Upgrade each secondary (stop → upgrade → start → wait for `SECONDARY`).
2. Connect to the **PRIMARY** and step it down:

```javascript
rs.stepDown(60)
```

3. Verify member states:

```javascript
rs.status().members.map(m => ({ name: m.name, state: m.stateStr }))
```

4. Upgrade the old primary (now a secondary), then start it.
5. Set FCV on the new primary (see [section 5](#5-feature-compatibility-version-fcv)).

## 8. Package reference

All packages **must be the same version** within a release line.

| Package | Example (7.0.48) | Example (8.0.12) |
|---|---|---|
| mongodb-org | `mongodb-org-7.0.48-1.el8.x86_64` | `mongodb-org-8.0.12-1.el8.x86_64` |
| mongodb-org-server | `mongodb-org-server-7.0.48-1.el8.x86_64` | `mongodb-org-server-8.0.12-1.el8.x86_64` |
| mongodb-org-database | `mongodb-org-database-7.0.48-1.el8.x86_64` | `mongodb-org-database-8.0.12-1.el8.x86_64` |
| mongodb-org-mongos | `mongodb-org-mongos-7.0.48-1.el8.x86_64` | `mongodb-org-mongos-8.0.12-1.el8.x86_64` |
| mongodb-org-tools | `mongodb-org-tools-7.0.48-1.el8.x86_64` | `mongodb-org-tools-8.0.12-1.el8.x86_64` |
| mongodb-org-database-tools-extra | `...-7.0.48-1.el8.x86_64` | `...-8.0.12-1.el8.x86_64` |

Separate packages (versioned independently):
- `mongodb-mongosh-2.8.3-1.el8.x86_64`
- `mongodb-database-tools-100.16.1-1.x86_64`

RPM filenames for the 8.0.12 minor upgrade:

```
mongodb-org-8.0.12-1.el8.x86_64.rpm
mongodb-org-database-8.0.12-1.el8.x86_64.rpm
mongodb-org-server-8.0.12-1.el8.x86_64.rpm
mongodb-org-mongos-8.0.12-1.el8.x86_64.rpm
mongodb-org-tools-8.0.12-1.el8.x86_64.rpm
mongodb-org-database-tools-extra-8.0.12-1.el8.x86_64.rpm
```

## 8. Package reference

### What each package does

| Package | Type | What it does | Needed for |
|---|---|---|---|
| `mongodb-org` | Metapackage | Installs no files itself. It pulls in the database, tools and shell packages in one command. | Convenience install/upgrade |
| `mongodb-org-database` | Metapackage | Pulls in `mongodb-org-server` and `mongodb-org-mongos`. | Convenience install/upgrade |
| `mongodb-org-server` | **Real package** | Contains `mongod`, the database daemon. Also ships `/etc/mongod.conf` and the `mongod.service` systemd unit. | **Every data node** (standalone, replica set, shard, config server) |
| `mongodb-org-mongos` | Real package | Contains `mongos`, the query router for sharded clusters. | Sharded clusters only; harmless on plain replica sets |
| `mongodb-org-tools` | Metapackage | Pulls in `mongodb-database-tools` and `mongodb-org-database-tools-extra`. | Convenience install/upgrade |
| `mongodb-database-tools` | Real package | Backup, restore and import/export utilities: `mongodump`, `mongorestore`, `mongoexport`, `mongoimport`, `bsondump`, `mongostat`, `mongotop`, `mongofiles`. | Backups and data movement |
| `mongodb-org-database-tools-extra` | Real package | Extra helper utilities such as `install_compass`, `mongoldap`, `mongokerberos` and `mongodecrypt`. | LDAP/Kerberos troubleshooting, optional |
| `mongodb-mongosh` | Real package | `mongosh`, the interactive shell used to connect and run admin commands. | Administration |

### Dependency tree

```
mongodb-org
├── mongodb-org-database
│   ├── mongodb-org-server              → mongod + mongod.conf + systemd unit
│   └── mongodb-org-mongos              → mongos
├── mongodb-org-tools
│   ├── mongodb-database-tools          → mongodump, mongorestore, ...
│   └── mongodb-org-database-tools-extra
└── mongodb-mongosh                     → mongosh
```

### Which packages change the running service?

| Package | Restart `mongod` needed after upgrade? |
|---|---|
| `mongodb-org-server` | **Yes**. The binary is replaced, so restart to load it. |
| `mongodb-org-mongos` | Only if you run `mongos` |
| `mongodb-database-tools`, `mongodb-mongosh`, `-tools-extra` | No. These are client-side utilities. |

### Version rules

- All `mongodb-org-*` packages must be the **same version** (for example, all `8.0.12`). Mixing versions breaks dependency resolution.
- `mongodb-mongosh` and `mongodb-database-tools` have **their own version numbers** (for example `2.8.3` and `100.16.1`). They are not tied to the server version.

### Example versions

| Package | 7.0.48 | 8.0.12 |
|---|---|---|
| mongodb-org | `mongodb-org-7.0.48-1.el8.x86_64` | `mongodb-org-8.0.12-1.el8.x86_64` |
| mongodb-org-database | `mongodb-org-database-7.0.48-1.el8.x86_64` | `mongodb-org-database-8.0.12-1.el8.x86_64` |
| mongodb-org-server | `mongodb-org-server-7.0.48-1.el8.x86_64` | `mongodb-org-server-8.0.12-1.el8.x86_64` |
| mongodb-org-mongos | `mongodb-org-mongos-7.0.48-1.el8.x86_64` | `mongodb-org-mongos-8.0.12-1.el8.x86_64` |
| mongodb-org-tools | `mongodb-org-tools-7.0.48-1.el8.x86_64` | `mongodb-org-tools-8.0.12-1.el8.x86_64` |
| mongodb-org-database-tools-extra | `...-7.0.48-1.el8.x86_64` | `...-8.0.12-1.el8.x86_64` |

Independent packages:
- `mongodb-mongosh-2.8.3-1.el8.x86_64`
- `mongodb-database-tools-100.16.1-1.x86_64`

### RPM files for a manual 8.0.12 upgrade

```
mongodb-org-8.0.12-1.el8.x86_64.rpm
mongodb-org-database-8.0.12-1.el8.x86_64.rpm
mongodb-org-server-8.0.12-1.el8.x86_64.rpm
mongodb-org-mongos-8.0.12-1.el8.x86_64.rpm
mongodb-org-tools-8.0.12-1.el8.x86_64.rpm
mongodb-org-database-tools-extra-8.0.12-1.el8.x86_64.rpm
```

### Check what is installed

```bash
rpm -qa | grep -i mongo | sort
rpm -qi mongodb-org-server     # details of one package
rpm -ql mongodb-org-server     # files it installed
```

### Config file note

If you edited `/etc/mongod.conf`, RPM keeps your version and may write the new default as `/etc/mongod.conf.rpmnew`. Compare the two after each upgrade:

```bash
diff /etc/mongod.conf /etc/mongod.conf.rpmnew
```
