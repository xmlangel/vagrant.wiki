```
VBoxManage list vms
vagrant package --base ubuntu --output ubnutu.box
vagrant box add ubuntu.box --name ubuntu_16.04
vagrant init ubuntu_16.04
vagrant up
```