```json
	{
		"type": "node",
		"request": "launch",
		"name": "Launch in Docker",
		"preLaunchTask": "npm",
		"runtimeExecutable": "docker-compose",
		"runtimeArgs": [ "up" ],
		"port": 5858,
		"restart": true,
		"localRoot": "${workspaceRoot}",
		"remoteRoot": "/code",
		"outFiles": [
			"${workspaceRoot}/dist/**/*.js"
		],
		"console": "integratedTerminal",
		"internalConsoleOptions": "neverOpen"
	},
```