Setting up the development environment for VS Code 
=================================================

Requirements:
-------------
- Docker
- VS Code
    - [Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)


Dev Container:
-------------
- Create `.devcontainer/Dockerfile` file
- Create `.devcontainer/devcontainer.json` file

```
// Dockerfile

ARG VARIANT="11"
FROM mcr.microsoft.com/vscode/devcontainers/java:0-${VARIANT}


RUN su vscode -c "umask 0002 && . /usr/local/sdkman/bin/sdkman-init.sh && sdk install maven"
```


``` 
// devcontainer.json
{
	"name": "Tracecompass DevContainer",
	"build": {
		"dockerfile": "Dockerfile",
		"args": {
			"VARIANT": "11"
		}
	},
	"features": {
        "ghcr.io/devcontainers/features/docker-from-docker:1": {
            "version": "latest",
            "enableNonRootDocker": "true",
            "moby": "true"
        }
    },
	"customizations": {
		"vscode": {
			// Set *default* container specific settings.json values on container create.
			"settings": {
				"terminal.integrated.defaultProfile.linux": "zsh"
			},
			// Add the IDs of extensions you want installed when the container is created.
			"extensions": [
				"vscjava.vscode-java-pack",
				"mhutchie.git-graph"
			]
		}
	},
	"mounts": [
		"source=${localEnv:HOME}/.ssh,target=/home/vscode/.ssh,type=bind",
	],
	"remoteUser": "vscode"
}
```


Open Dev Container:
-------------------
- Open the folder *tracecompass* with VS Code
- Open the command prompt `CTRL+SHIFT+P`
- Run the *Remote-Containers: Reopen In Container* command






