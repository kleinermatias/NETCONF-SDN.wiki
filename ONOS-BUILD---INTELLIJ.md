# Install and Setup IntelliJ IDEA Community Edition 2018.1.6. 
 
1- **Download IntelliJ 2018.1.6**  
[**Download**](https://download.jetbrains.com/idea/ideaIC-2018.1.6.tar.gz)

2- **Unpack the ideaIC**  
`$ sudo tar xf ideaIC-2018.1.6.tar.gz -C /opt/`

3- **Switch to the bin directory**  
`$ cd /opt/idea-IC-181.5540.7/bin/`

4- **Run the script**  
`$ sudo ./idea.sh`

5- **Install Bazel plugin**  
_Settings > Plugins > Install > Browse Repositories, and search for 'Bazel'_

6- **Install Bazel**   
(ARCH Linux)  
`$ yaourt -S --noconfirm bazel`

(Ubuntu-Debian Linux)  
https://docs.bazel.build/versions/master/install-ubuntu.html

7- **Import Project**  
Import Bazel project > From BUILD File > Select BUILD File from onos. 

> **NOTA**: Si ocurre algun error con las versiones de bazel, renombrar onos/tools/build/bazel/bazel_version.bzl   
if not native.bazel_version.startswith("0.16.")