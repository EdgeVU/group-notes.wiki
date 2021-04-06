### What hardware we have 
```bash
[atr@node1 ~]$ lspci | grep -i Mellanox 
86:00.0 Infiniband controller: Mellanox Technologies MT416842 BlueField integrated ConnectX-5 network controller
86:00.1 Infiniband controller: Mellanox Technologies MT416842 BlueField integrated ConnectX-5 network controller
86:00.2 DMA controller: Mellanox Technologies MT416842 BlueField SoC management interfac
[atr@node1 ~]$ 
```
The guide is available here: https://docs.mellanox.com/display/bluefieldsniceth/Hardware+Installation 

###
Installing MOFED : https://www.mellanox.com/products/infiniband-drivers/linux/mlnx_ofed 

April 6th 2021 : [[mlx4-installation-log]] on node 3 