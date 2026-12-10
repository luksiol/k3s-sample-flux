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
  mountOptions:
    - nfsvers=4.1
    - rsize=1048576
    - wsize=1048576
    - hard
    - timeo=600
    - retrans=2
    - noresvport
    - noac
  claimRef:
    namespace: sample-apps
    name: test-app-pvc-nfs-static
  csi:
    driver: nfs.csi.k8s.io
    volumeHandle: k3s-nfs.internal-k3s-nfs-static-pv
    volumeAttributes:
       server: k3s-nfs.internal
       share: /var/nfs/k3s-nfs-static-pv
```