## Start Server
Starts a Minecraft server (if it's not already running).  
Waits for the server to start, and posts a Discord message with the public IP once it's running.
  
### Path
/minecraft/servers/start

### Query Params
```
instanceId: string
```

### Method
GET

### Lambda Function
- Name: `team_casual_minecraft_start-server`
- Runtime: `Python 3.9`

### Authentication
- Custom Authorizer

### Response
200 OK if Server was started successfully.
