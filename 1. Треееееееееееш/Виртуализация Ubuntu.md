# Виртуализация Ubuntu

```sh
sudo kvm-ok

sudo apt install virt-manager
sudo systemctl enable --now libvirtd
# sudo systemctl disable libvirtd
# sudo systemctl start libvirtd
sudo systemctl status libvirtd
sudo usermod -aG libvirt,kvm $USER

restart

virt-manager

sudo apt install bridge-utils

# sudo systemctl restart libvirtd

ip link show
sudo virt-install --name ubuntu-server-01 --ram 4096 --vcpus 2 --disk path=/var/lib/libvirt/images/ubuntu-server-01.qcow2,size=40 --os-variant ubuntu24.04 --network bridge=br0 --graphics vnc,listen=0.0.0.0 --cdrom /var/lib/libvirt/images/ubuntu-24.04-live-server-amd64.iso --boot uefi

# ???
sudo nano /etc/libvirt/libvirtd.conf
sudo nano /etc/libvirt/qemu.conf
sudo systemctl restart libvirtd.service

# ???
sudo apt install spice-vdagent virtiofsd
# Для Windows просто нажмите «Загрузить и установить exe-файл spice-guest-tools»
sudo mount -t virtiofs share /home/USERNAME/Documents/share
# ???
sudo nano /etc/fstab
# share-name-here   /path/to/mount/in/guest  virtiofs   defaults  0   0
```
