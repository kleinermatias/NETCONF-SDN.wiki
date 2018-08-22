
### 1) Install yuma in the device.

`$ sudo bash /compile_yuma123/utils_scripts/remote_install_yuma.sh`


### 2) Install the cli-mxp module.

`$ sudo bash /examples_modules/utils_scripts/pruba.sh.sh root 172.16.0.41 cli-mxp nios2`

### 3) In the device, run:
`$ monitor`  
`$ cd ~/usrapp/sbin/ && ./netconfd --module=cli-mxp --log-level="debug4" --superuser=root --with-startup=true`

### 4) Execute the yuma client:
`$ yangcli --user=root --server=172.16.0.41 --pass=123 --timeout=120`
