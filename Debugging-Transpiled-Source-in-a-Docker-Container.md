Create a directory to work from:

```
mkdir app
$ cd app
```

We need 5 files:

- A TypeScript file to contain the actual app code
- A package.json to define the npm dependencies and the entry point
- A Dockerfile to package the whole app in a container
- A Compose file to set up a development environment.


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