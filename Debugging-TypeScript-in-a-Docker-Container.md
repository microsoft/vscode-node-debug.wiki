This recipe shows how to run and debug a VS Code TypeScript project in a Docker container.

Create a new project 'server' in VS Code.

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

This is a trivial http server that serves a self-refreshing page showing a request counter. 

Add a `tsconfig.json` file in the `src` folder that tells the TypeScript compiler that we need source maps and where to put them:

```ts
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
    "debug": "./node_modules/.bin/nodemon --watch ./dist --debug=5858 --nolazy ./dist/index.js",
    "docker-debug": "docker-compose up",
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

- The 'build' script uses the TypeScript compiler to translate the source into JavaScript in the 'dist' folder.
- The 'watch' script runs the TypeScript compiler in 'watch' mode: whenever the TypeScript source is modified, it is transpiled into the 'dist' folder.
- The 'debug' script uses 'nodemon' to watch for changes in the 'dist' folder and restart the node runtime in debug mode.
- The 'docker-debug' script creates a docker image for debugging. 
- The 'start' script runs the server in production mode.

Create a `task.json` inside the `.vscode` folder:

```ts
{
  "version": "0.1.0",
  "tasks": [
    {
      "taskName": "tsc-watch",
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
The 'tsc-watch' task runs the npm 'watch' script and registers as the VS Code 'build' command.
The build command will be automatically triggered whenever a debug session is started but it can be triggered manually as well.

You can now run the server locally 
```
npm install
npm run build
npm run start
```
and opening a browser on localhost:3000

For running the server in a docker container we need a `Dockerfile` in the root of your project:

```dockerfile
FROM node:6.5.0-slim

WORKDIR /server

COPY . /server
RUN npm install
RUN npm run build

CMD [ "npm", "start" ]
```

This creates the docker image from a node runtime image, copies the VS Code project into a `/code` folder and runs `npm install` to load the required npm modules and the 'build' script to build the server. Finally it starts the server via the npm 'start' script.

You can build and run a docker image 'server' with these steps:

```
docker build -t server .
docker run -p 3000:3000 server
```

For debugging this server in the Docker container we could just make node's debug port 5858 available (via the '-p' flag) and attach VS Code to this.

But 

For development we want to 

Create a `docker-compose.yml` file side-by-side to the `Dockerfile`:

```yml
version: "2"

services:
  web:
    build: .
    command: npm run nodemon
    volumes:
      - ./dist:/server/dist
    ports:
      - "3000:3000"
      - "5858:5858"
```

The launch configuration uses 'docker-compose' to build the image and launch the server in development mode and the attaches the node debugger:    

```ts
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