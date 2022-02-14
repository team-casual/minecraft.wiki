# Pre-requisites
- EC2 Instance
  - Type: t2.medium
  - OS: Linux
  - Java
    - Install through amazon extras: `sudo amazon-linux-extras install java-openjdk11`.
    - Install manually: https://stackoverflow.com/questions/69243384/how-do-i-install-jdk-17-on-my-aws-ami-ec2-instance
  - Minecraft Server JAR file: https://www.minecraft.net/en-us/download/server

# Start the Minecraft Server Manually
Save the Server.jar file to `/home/ec2-user/minecraft`.  
<i>(You can use wget on the download link from minecraft.net).</i>
  
## Run the server.jar file  
`java -Xmx1024M -Xms1024M -jar minecraft_server.1.16.4.jar nogui`  
<i>You should get an error mentioning the EULA agreement.</i>
  
## Edit the EULA file
`nano eula.txt`  
Set `eula=false` to `eula=true`  
Hit `ctrl+x` to save
  
## Re-Run the server.jar file  
`java -Xmx1024M -Xms1024M -jar minecraft_server.1.16.4.jar nogui`

## Set Inbound rules on the Security Group for the EC2 Instance  
Minecraft runs on port 25565, so we need to allow inbound connections.  
<i>this is what my security group inbound rules look like:</i>
  
![image](https://user-images.githubusercontent.com/16911902/153958864-373cfdc5-cc99-4c32-846c-6ece1546b1cc.png)




[Manually create server and run it](https://phoenixnap.com/kb/minecraft-dedicated-server)