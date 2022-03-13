## Stop Server
Stops a Minecraft server (if it's not already stopped).
  
### Path
/minecraft/servers/stop

### Method
GET

### Lambda Function
- Name: `team_casual_minecraft_stop-server`
- Runtime: `Python 3.9`

### Authentication
- Custom Authorizer

### Response
200 OK if Server was stopped successfully.
