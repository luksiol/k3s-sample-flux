## Create disk via govc
```
export GOVC_URL='https://vcenter.home.lab'
export GOVC_USERNAME='administrator@vsphere.local'
export GOVC_PASSWORD='ExamplePass@456'
export GOVC_INSECURE=true
export GOVC_DATACENTER='mydc1'

alias govc='docker run --rm -it --network host -e GOVC_URL -e GOVC_USERNAME -e GOVC_PASSWORD -e GOVC_INSECURE -e GOVC_DATACENTER vmware/govc /govc'
```

### Test conection
govc ls

### Create disk
govc disk.create -ds="DatastoreNFS3" -size 3G test-static-disk

*get returned id*

### Useful commands
govc disk.ls -json -ds="DatastoreNFS3" | grep -E '"id"|"name"|"filePath"'  (we can identify vmdk in filePath)
govc volume.ls


```yaml
---
apiVersion: v1
kind: PersistentVolume
metadata:
  name: k3s-vmware-static-pv
spec:
  capacity:
    storage: 3Gi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  claimRef:
    namespace: sample-apps
    name: test-app-pvc-vmware-static
  csi:
    driver: csi.ovirt.org
    volumeHandle: "8580bca8-4884-464b-a79e-983b9524eb89"
    fsType: ext4
```
