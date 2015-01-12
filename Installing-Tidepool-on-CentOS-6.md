Prerequisites: CentOS Netinstall ISO image, or a bare-bones CentOS server installation

Prepare:
1 Install CentOS 6.6, or obtain a clean CentOS system

2 Update the system:  
`    sudo yum update`
    `sudo yum -y upgrade`

3 Install Apache and PHP  
`    sudo yum -y install apache2 php5 php5-dev php-pear`

4 Add the following to /etc/yum.repos.d/mongodb.repo  
`    [mongodb]`  
    `name=MongoDB Repository`  
    `baseurl=http://downloads-distro.mongodb.org/repo/redhat/os/x86_64/`  
    `gpgcheck=0`  
    `enabled=1`  

5 Then type:  
`    sudo yum -y install mongo-10gen mongo-10gen-server`
