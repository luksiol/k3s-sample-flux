Static create PV:

```yaml
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: k3s-static-pv
spec:
  capacity:
    storage: 3Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: "ovirt-nvme"
  claimRef:
    namespace: sample-apps
    name: test-app-pvc-ovirt-static
  csi:
    driver: csi.ovirt.org
    volumeHandle: "<uuid-disk-from-ovirt>"
    fsType: ext4
```