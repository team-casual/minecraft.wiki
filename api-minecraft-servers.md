## List Servers
### Path
/minecraft/servers

### Method
GET

### Lambda Function
- Name: `team_casual_minecraft_list-servers`
- Runtime: `Python 3.9`

### Authentication
- Custom Authorizer

### Example Response
```
{
	"running": [
		{
			"serverName": "string",
			"serverType": "string:<vanilla|modded>",
			"minecraftVersion": "string",
			"launchTime": "dateTime",
			"availabilityZone": "string",
			"publicDnsName": "string",
			"publicIpAddress": "string",
			"instanceState": "string"
		}
	],
	"stopped": [
		{
			"serverName": "string",
			"serverType": "string:<vanilla|modded>",
			"minecraftVersion": "string",
			"availabilityZone": "string",
                        "instanceId": "string"
			"instanceState": "string"
		}
	]
}
```
<hr/>