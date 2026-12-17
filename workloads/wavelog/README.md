# Wavelog

Self-hosted amateur radio logbook served at `wavelog.k8s.muskegg.com`.

Pinned version: **3.2.6** (`ghcr.io/wavelog/wavelog:3.2.6`), paired with `mariadb:11.8`.

## Prerequisites (1Password)

Before Argo CD syncs this workload, create an item **`wavelog`** in the **`muskeg-platform`** 1Password vault with a concealed field:

- `mariadb-password`: strong random password (for example `openssl rand -hex 24`)

External Secrets syncs `wavelog/mariadb-password` into the `wavelog-db` Secret before MariaDB initializes its database.

## Persistent storage

Two `local-path` PVCs are provisioned with `Prune=false,Delete=false`:

- `wavelog-mariadb` (`10Gi`): MariaDB data directory (`/var/lib/mysql`)
- `wavelog-data` (`5Gi`): Wavelog persistent directories mounted via `subPath`:
  - `config` -> `/var/www/html/application/config/docker` (`config.php`, `database.php`)
  - `uploads` -> `/var/www/html/uploads`
  - `userdata` -> `/var/www/html/userdata`

Both deployments use `strategy: Recreate` because `local-path` volumes are `ReadWriteOnce`.

## First-time setup

Once the pods are running and DNS/ingress is active, open:

```
https://wavelog.k8s.muskegg.com/install/
```

Use the following database settings in the web installer:

- **Hostname**: `wavelog-db`
- **Username**: `wavelog`
- **Password**: the `mariadb-password` value from 1Password
- **Database**: `wavelog`

Calling the installer via `https://wavelog.k8s.muskegg.com/install` configures Wavelog's base URL automatically. On subsequent restarts, the entrypoint detects `config.php` and `database.php` in `/var/www/html/application/config/docker` and locks `/install`.
