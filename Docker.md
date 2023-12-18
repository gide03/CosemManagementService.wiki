# Deploy the services using docker
For better release versioning, we can use docker. Docker will makes our micro services run in isolates environment. Just imagine a single physical device used for sharing to multiple services runs together.

## Using docker compose
Our minimum system requirements need services such as:
1. nginx (3rd party service. Not inside this repository)
2. mongodb (3rd party service. Not inside this repository)
3. frontend server (Nodejs)
4. backend server (Python flask)

Each frontend and backend directory has its own Dockerfile. And on the root of directory we have yaml file that define our service, it makes help us to see a single service rather than 4 services.

## How to deploy
1. First thing first, we need to setup the nginx and mongodb.
2. Open terminal, open to repository path
3. Run this command: `docker compose up --build`

> About the command. The command will run the result (compose) after build docker image