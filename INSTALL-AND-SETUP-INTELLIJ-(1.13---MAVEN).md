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
 
9- **Build Project**  
`$ cd $ONOS_ROOT/tools/package/archetypes && mci` 
