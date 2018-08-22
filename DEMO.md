
### 1) Install yuma in the device.

`$ cd ./compile_yuma123/utils_scripts && sudo bash ./remote_install_yuma.sh root 172.16.0.41 nios2`


### 2) Install the cli-mxp module and startup config.

`$ cd ./examples_modules/utils_scripts && bash ./pruba.sh root 172.16.0.41 cli-mxp nios2`  
`$ scp -r ./startup-cfg.xml root@172.16.0.41:/root/.yuma/`

### 3) In the device, run:
`$ monitor`  
`$ cd ~/usrapp/sbin/ && ./netconfd --module=cli-mxp --log-level="debug4" --superuser=root --with-startup=true`

### 4) Execute the yuma client:
`$ yangcli --user=root --pass=123 --timeout=120 --server=172.16.0.41`

### 5) Test ping
`$ ssh usuario@ruka`  
`$ sudo service networking restart`  
`$ ping6 -I enp1s0f0 2607:f0d0:2001:a::3`  