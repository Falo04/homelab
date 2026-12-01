# PVC backup and restore

## Add backups to a volume

Create the Garage bucket and key, then `pvc-backup-secret.sops.yaml` producing
Secret `pvc-backup-s3` with `ACCESS_KEY_ID`, `ACCESS_SECRET_KEY` and
`RESTIC_PASSWORD`.

`pvc-backup-values.yaml`:

```yaml
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: pvc-backup-values
data:
  claimName: <app>-data
  repository: s3:https://s3.nas.felixwallner.com/<app>-bucket/restic
  sqliteDatabases: "db/<app>.db" # PVC-relative, space separated, may be ""
```

`kustomization.yaml`:

```yaml
namespace: <app>

resources:
  - pvc-backup-values.yaml
  - pvc-backup-secret.sops.yaml
  - pvc.yaml

components:
  - ../../../base/pvc-backup
```

## Restore

Automatic for an empty volume: the `pvc-restore` Job runs on every Argo CD sync
before the app starts and restores the latest snapshot if the PVC is empty. A
fresh cluster or a deleted PVC just needs a sync.

A volume with data in it is left alone. To roll back to an older state, stop
the app, then in a pod that mounts the claim writable:

```bash
# SQLite databases
restic restore <snapshot> --target /restore --include /staging/sqlite
cp /restore/staging/sqlite/<app>.db /data/db/<app>.db

# rest of the volume
restic restore <snapshot> --target /restore --include /data
cp -a /restore/data/. /data/

# on permission errors (wallos: uid 82)
chown -R 82:82 /data
```

The backup CronJob refuses to snapshot an empty `/data`, so a failed restore
never overwrites `latest` with nothing.
