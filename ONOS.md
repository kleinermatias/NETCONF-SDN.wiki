## Version : 1.13.2
Descargamos imagen docker :
`$ docker pull onosproject/onos:1.13.2`

Iniciamos la imagen :
`$ docker run -it onosproject/onos:1.13.2`

Manage ONOS: # password is karaf
`$ ssh -p 8101 karaf@docker-ip-onos`

Comandos : 

`onos-app 172.17.0.2 reinstall! target/.oar`

`apps -a -s`

`app activate org.onosproject.drivers.netconf`
 
`curl -X POST -H "content-type:application/json" http://172.17.0.2:8181/onos/v1/network/configuration -d @/home/matias/Escritorio/NETCONF-SDN/prueba.json --user onos:rocks`


`docker stop $(docker ps -a -q) && docker rm $(docker ps -a -q)`