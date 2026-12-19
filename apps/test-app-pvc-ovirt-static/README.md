1. Create disk in Ovirt and get uuid
2. Create Static PV:

```yaml
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: k3s-ovirt-static-pv
spec:
  capacity:
    storage: 3Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  claimRef:
    namespace: sample-apps
    name: test-app-pvc-ovirt-static
  csi:
    driver: csi.ovirt.org
    volumeHandle: "<uuid-disk-from-ovirt>"
    fsType: ext4
```