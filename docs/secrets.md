# Secrets

## Keys

Every file is encrypted to two age keys (`.sops.yaml`):

- **owner key**: for editing locally
- **cluster key**: used by the operator (`sops-age-key` Secret in
  `sops-secrets-operator`); also works locally

Either one decrypts every file.

## Editing

```fish
read -sx SOPS_AGE_KEY   # owner key (AGE-SECRET-KEY-PQ-1…)
sops edit apps/<infra|services>/<app>/<name>.sops.yaml
set -e SOPS_AGE_KEY
```

Or set `SOPS_AGE_KEY_CMD` to a command that prints the key, so sops fetches it
on every call and nothing stays in the environment.

Commit and push. If the file's header comment says so, restart the app:

```bash
kubectl -n <namespace> rollout restart deploy/<name>        # or statefulset/<name>
```

Never `sops decrypt <file> > <file>`. Once per clone:

```bash
pre-commit install
```

## Adding

```bash
sops edit apps/<infra|services>/<app>/<name>.sops.yaml
```

Replace the example content with:

```yaml
apiVersion: isindir.github.com/v1alpha3
kind: SopsSecret
metadata:
  name: <secret-name>
spec:
  secretTemplates:
    - name: <secret-name>
      stringData:
        SOME_KEY: some-value
```

Add the file under `resources:` in the app's `kustomization.yaml`.

## Rotating keys

1. New cluster key: add it to the `sops-age-key` Secret next to the old one
   (`keys.txt`, one key per line) and restart the operator.
2. Change the keys in `.sops.yaml`.
3. Re-encrypt every file (with a key that is still valid in `SOPS_AGE_KEY`):

   ```fish
   for f in (git ls-files '*.sops.yaml' | grep -v '^\.sops\.yaml$'); sops updatekeys -y $f; end
   ```

4. Push, check `kubectl get sopssecrets -A`, then remove the old key from
   `sops-age-key`.
5. Leaked key: also rotate every secret value, the git history keeps the old
   ciphertexts.
