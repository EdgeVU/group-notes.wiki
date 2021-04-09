# How to run KubeEdge locally
Using KVM to run KubeEdge on your local machine

## Seting up the machines

1. Get the Ubuntu 20.04 server iso: https://releases.ubuntu.com/20.04/
2. Install KVM: https://linuxize.com/post/how-to-install-kvm-on-ubuntu-20-04/

To manage VMs, either use the 'virsh' command, the 'qemu-system-x86_64' command , or use the Virtual Machine Manager application (GUI).

3. Create a VM called 'template' using the Ubuntu 20.04 iso. Install the OpenSSH server (this is an option during the installation). Keep this VM as is, we will clone it to create VMs we will actually use. In this way if a VM gets corrupted in some way and you need a new one, you can simply clone this template without having to install Ubuntu from scratch.
4. Clone the template VM twice, call the first VM 'cloud' and the second VM 'edge1'. These will represent a single KubeEdge cloudcore and edgecore. 
5. Change the IP of the VMs: https://bobcares.com/blog/virsh-set-ip-address/ and https://serverfault.com/questions/627238/kvm-libvirt-how-to-configure-static-guest-ip-addresses-on-the-virtualisation-ho

To login via SSH, start the VM and do 'ssh username@ip' with the username being the one you chose during installation, and the ip you can find via: https://www.cyberciti.biz/faq/find-ip-address-of-linux-kvm-guest-virtual-machine/

6. Change the hostname of the VMs to 'cloud' and 'edge1': Either use 'sudo hostnamectl set-hostname 'name' or https://www.cyberciti.biz/faq/ubuntu-change-hostname-command/
7. Check if the host can see both VMs and the VMs can see each other and the host by using the 'ping' command.

## Installing Kubernetes


## Installing KubeEdge
