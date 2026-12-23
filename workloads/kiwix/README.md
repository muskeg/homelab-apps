# Kiwix

Serves all `.zim` files in the NAS export
`hokan.home.muskegg.com:/mnt/naspool/kiwix` at `kiwix.k8s.muskegg.com`.

The NFS export is mounted read-only. The container runs as UID 3002 and GID 1001,
so the NAS must allow that identity to traverse the export and read the ZIM files.
Kiwix discovers files when the pod starts; restart the Deployment after adding
or removing files:

```bash
kubectl rollout restart deployment/kiwix -n kiwix
```
