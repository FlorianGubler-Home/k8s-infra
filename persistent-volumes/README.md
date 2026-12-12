# NAS storage

The `nas-smb` StorageClass dynamically provisions a separate directory on the
configured Samba share for each PVC, including PVCs in other namespaces. The
dev cluster uses `Drive1`; prod uses `Drive2`. The SMB CSI driver is installed
by the `smb-csi` tasks in the Kubernetes setup playbook. Nodes and the
controller need DNS resolution and TCP 445 access to the NAS.

Argo CD must render this chart using the appropriate `env/dev.yml` or
`env/prod.yml`. Each environment supplies the encrypted credentials for the
strict-scoped `default/nas-credentials` SealedSecret. To seal each value for
the target cluster in Bash, run the following twice, once for the username and
once for the password, and put the respective output in `nas.encryptedUsername`
and `nas.encryptedPassword`:

```bash
read -r -s -p "Samba value: " SMB_VALUE; echo
printf '%s' "$SMB_VALUE" | kubeseal --raw \
  --controller-name sealed-secrets-controller --controller-namespace kube-system \
  --namespace default --name nas-credentials
echo
unset SMB_VALUE
```

Check that `kubeseal` succeeds. Seal separately for each cluster and never
commit plaintext credentials.

An application can request a PVC in its own namespace:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: example-nas
spec:
  storageClassName: nas-smb
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 1Gi
```

The requested size is not a quota or reserved capacity: all PVC directories
share the USB stick's free space. The reclaim policy is `Retain`, so deleting a
claim leaves its PV and data for manual recovery and cleanup.

The configured mount options present files as UID/GID 1000 with modes 0660 and
0770. Workloads must run with a compatible UID or group, or the mount options
must be adjusted. Samba enforces server-side permissions with the Samba account.
For example, the current Grafana deployment uses UID 472 and cannot write with
these defaults. Grafana's existing `manual` PVC must also be recreated to
change its StorageClass; back up and migrate any existing data first. SQLite on
SMB may not be suitable for production workloads.

The former `nas-001` static PV pointed at the share root and is no longer
rendered. Before allowing Argo CD to prune it, check whether it is bound or
contains data in use. Dynamic PVCs use new subdirectories and do not
automatically migrate existing files. Do not mount the old static PV and new
PVCs concurrently without accounting for their overlapping paths. Keep
independent backups.
