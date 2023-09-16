# Deployment
Create a VPS on your service of choice: GCP, Azure, AWS, Linode, Ionos, etc 

L  --> Alma Linux <br /> 
A  --> Nginx  <br /> 
M  --> Apache Spark <br /> 
P  --> Rust  <br /> 

The Cloud Computing Club currently uses two Ionos servers. 
## Server Setup Basic Steps  

### Create User
    useradd {username}
    passwd {desired passwd} 

### Change User [Password](https://www.ionos.com/digitalguide/server/configuration/change-linux-password)
    $ passwd
    Enter a new UNIX password:
    Re-enter the new UNIX password:
    [reference](https://www.ionos.com/digitalguide/server/configuration/change-linux-password)

### SSH Key For user 
 From local Linux machine check if you will overwrite existing ssh key <br /> 

     ls -la ~/.ssh 

 Create key with the following command:  <br /> 
       
     ssh-keygen -b 4096


 Copy key to  to VPS with command:  <br /> 
      
     ssh-copy-id {username}@{serverIP}
### Give Users Sudo
    * vim /etc/sudoers
    * Check that wheel group is not commented out 
    * usermod -aG wheel {username} 
### Add a project folder in home directory
     mkdir 'Avatar'
     chmod -R 755 

# Server Connection
![image](https://github.com/3C-SCSU/Avatar/assets/114175379/ccab1079-c563-4d1c-8a8c-1b5a5204578c)

[video here](https://www.youtube.com/watch?v=33dEcCKGBO4)

# Adding user to group with sudo su -
![image](https://github.com/3C-SCSU/Avatar/assets/114175379/808a8fa3-bc96-4a76-bfef-e24870b62dd8)

[reference](https://www.ionos.com/help/server-cloud-infrastructure/server-administration/creating-a-sudo-enabled-user/)

# Deleting user

 
![image](https://github.com/3C-SCSU/Avatar/assets/114175379/808e93d5-e05e-4f4e-a572-d543186ffe23)

[reference](https://www.scaler.com/topics/how-to-delete-user-in-linux)



 