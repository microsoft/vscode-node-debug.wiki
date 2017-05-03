This recipe was inspired by the excellent blog post https://blog.docker.com/2016/07/live-debugging-docker/.
It adds additional information about:
- how to make this work with transpiled source
- how to use a single launch configuration to launch docker and attach the node debugger 

Create a new project in VS Code.

We need these files files:

- A TypeScript file with the actual app code
- A package.json to define the npm dependencies and the entry point
- A Dockerfile to package the whole app in a container
- A Compose file to set up a development environment
- A launch configuration that launches the app in Docker and attaches the debugger 

Create a folder 'src' with a file `index.ts`:

```ts
import * as http from 'http';

let reqCnt = 1;

http.createServer((req, res) => {
	res.writeHead(200, { 'Content-Type': 'text/html' });
	res.end(`<html><head><meta http-equiv="refresh" content="2"></head><body>Request Count : ${reqCnt}</body></html>`);
	console.log("handled request: " + reqCnt++);
}).listen(3000);
```

Add a `tsconfig.json` file in the src folder that tells the TypeScript transpiler that we need source maps and where to put them:

```json
{
    "compilerOptions": {
        "target": "es6",
        "module": "commonjs",
        "moduleResolution": "node",
        "outDir": "../dist",
        "sourceMap": true
    }
}
```

Create this `Dockerfile` in the root of your 'app' project:

```dockerfile
# Use an official node runtime as a base image
FROM node:6.5.0-slim

WORKDIR /code

RUN npm install -g nodemon

COPY package.json /code/package.json
RUN npm install && npm ls
RUN mv /code/node_modules /node_modules

# Copy over and build the server
COPY . /code

# And set the default command to start the server
CMD ["npm", "start"]
```

Create a `docker-compose.yml` file side-by-side to the `Dockerfile`:

```yml
version: "2"

services:
  web:
    build: .
    command: nodemon --debug=5858
    volumes:
      - .:/code
    ports:
      - "3000:3000"
      - "5858:5858"
```

The launch configuration:

```json
{
  // Use IntelliSense to learn about possible Node.js debug attributes.
  // Hover to view descriptions of existing attributes.
  // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
  "version": "0.2.0",
  "configurations": [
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
    }
  ]
}```
