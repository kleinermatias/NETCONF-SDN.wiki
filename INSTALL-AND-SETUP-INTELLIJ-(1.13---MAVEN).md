# Install and Setup IntelliJ IDEA Community Edition 2018.1.6. 
 
1- **Download IntelliJ 2018.1.6**  
[**Download**](https://download.jetbrains.com/idea/ideaIC-2018.1.6.tar.gz)

2- **Unpack the ideaIC**  
`$ sudo tar xf ideaIC-2018.1.6.tar.gz -C /opt/`

3- **Switch to the bin directory**  
`$ cd /opt/idea-IC-181.5540.7/bin/`

4- **Run the script**  
`$ sudo ./idea.sh`

5- **Download onos**  
`$ git clone https://github.com/opennetworkinglab/onos.git`

6- **Switch branch**     
`$ git checkout onos-1.13`

7- **Import Project**  
Import project > select .pom file. 

8- **Publish the artifacts**  
`$ cd $ONOS_ROOT && onos-buck-publish-local` 
 
9- **Build Project (BUCK)**  
`$ cd $ONOS_ROOT && tools/build/onos-buck build onos --show-output`

10- **Install app**   
`$ cd $ONOS_ROOT/buck-out/gen/drivers/fujitsu/onos-drivers-fujitsu-oar`    
`$ onos-app onos-ip reinstall! ./app.oar` 


> **NOTA1:** Para correr los test:  
$ cd $ONOS_ROOT && tools/build/onos-buck test


> **NOTA2:** Para compilar y correr el onos localmente (sin docker):  
$ cd $ONOS_ROOT && tools/build/onos-buck run onos-local -- clean debug


> **NOTA3:** To attach to the ONOS CLI console, run:  
$ cd $ONOS_ROOT && tools/test/bin/onos karaf@localhost





curl -X POST -H "content-type:application/json" http://127.0.0.1:8181/onos/v1/network/configuration -d @/home/mkleiner/Escritorio/NETCONF-SDN/onos/dispositivo.json --user onos:rocks


