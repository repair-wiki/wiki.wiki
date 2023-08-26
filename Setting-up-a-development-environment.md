## Required software

In order to use the development environment provided with this project you need to install the following software:
- Docker

On Windows systems you will also have to install the following:
- WSL2 with Docker support enabled (See https://docs.docker.com/desktop/wsl/ for more information) 

## Configuring the .env file
The project repository contains a [.env.example](https://github.com/repair-wiki/wiki/blob/main/.env.example) file, create a copy of it at ``.env`` and modify where needed.

## Starting the container

Run the following command to run the container in the background:
```
make run-bg
```

## Initializing the database and Semantic Mediawiki

Run the following command to initialize the database:

```
make init
```

After the last command has completed run the following command:
```
make update
```

After doing this, you should end up with a working development instance of Mediawiki running at the port defined in the .env file.

