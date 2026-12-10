Static create PV:

```yaml
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: k3s-nfs-static-pv
spec:
  capacity:
    storage: 3Gi
  accessModes:
    - ReadWriteMany
  persistentVolumeReclaimPolicy: Retain
  claimRef:
    namespace: sample-apps
    name: test-app-pvc-nfs-static
  csi:
    driver: nfs.csi.k8s.io
    volumeHandle: k3s-nfs.internal-k3s-nfs-static-pv
    volumeAttributes:
       server: 192.168.1.10
       share: /var/nfs/k3s-nfs-static-pv
```