This recipe was inspired by the excellent blog post https://blog.docker.com/2016/07/live-debugging-docker/.
It adds additional information about:
- how to make this work with transpiled source
- how to use a single launch configuration to launch docker and attach the node debugger 

Create a new project in VS Code.

We need these files:

- A TypeScript file with the actual app code
- A tsconfig.json that configures the transpilation of TypeScript to JavaScript
- A package.json to define the npm dependencies and the entry point
- A Dockerfile to package the whole app in a container
- A Compose file to set up a development environment
- A launch configuration that launches the app in Docker and attaches the debugger 

Create a folder `src` with a file `index.ts`:

```ts
import * as http from 'http';

let reqCnt = 1;

http.createServer((req, res) => {
	res.writeHead(200, { 'Content-Type': 'text/html' });
	res.end(`<html><head><meta http-equiv="refresh" content="2"></head><body>Request Count : ${reqCnt}</body></html>`);
	console.log("handled request: " + reqCnt++);
}).listen(3000);
```

This is a trivial http server that serves a single self-refreshing page with a request counter. 

Add a `tsconfig.json` file in the `src` folder that tells the TypeScript compiler that we need source maps and where to put them:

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

Add this `package.json` which lists the dependencies and defines some scripts for building and running the server:

```json
{
  "name": "app",
  "version": "0.0.0",
  "scripts": {
    "watch": "node ./node_modules/typescript/bin/tsc -w -p ./src",
    "nodemon": "./node_modules/.bin/nodemon --watch ./dist --debug=5858 --nolazy ./dist/index.js",
    "start": "node ./dist/index.js"
  },
  "devDependencies": {
    "@types/node": "^6.0.50",
    "typescript": "^2.3.2",
    "nodemon": "^1.11.0"
  },
  "main": "./dist/index.js"
}
```

Create a `task.json` inside `.vscode` folder:

```ts
{
  // See https://go.microsoft.com/fwlink/?LinkId=733558
  // for the documentation about the tasks.json format
  "version": "0.1.0",
  "tasks": [
    {
      "taskName": "tsc watch",
      "command": "npm",
      "args": [ "run", "watch" ],
      "isBackground": true,
      "isBuildCommand": true,
      "problemMatcher": "$tsc-watch",
      "showOutput": "always"
    }
  ]
}
```

Create this `Dockerfile` in the root of your project:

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

The launch configuration uses 'docker-compose' to build the image and launch the server in development mode and the attaches the node debugger:    

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "node",
      "request": "launch",
      "name": "Launch in Docker",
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
}
```