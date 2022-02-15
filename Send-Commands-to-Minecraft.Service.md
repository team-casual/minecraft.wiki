Adding FiFo Named Pipe to send commands to the service: https://superuser.com/questions/1478601/using-systemds-exec-command-to-pass-commands-to-the-process

Assuming the named pipe `minecraft.control` has been created:  
While the service is running, use the following command to send a message through the FIFO:
```
echo "/help" > /run/minecraft.control 
```
<i>This will run the command `/help` on the server.