# ADAPT PAYLOAD SIMULATION REPOSITORY

This is where the Basilisk simulation work and model training will be done

## EXPLANATION

Docker is a tool that software engineers use to reproduce apps / services accross heterogenous systems. Basically you can think of docker as a lightweight VM or Emulator, even though that isn't technically accurate. Essentially, any computer with docker on it can run this repository through docker so we don't have to worry about different operating systems or environments on each person's host computer. Results collected from this repository should be 100% reproducible.

### What are Dockerfile and docker-compose.yml?

Dockerfile and docker-compose.yml are tools used to create the docker environment. Everything you want installed inside of the container should go into the dockerfile. It is not recommended to install things inside the container with the command line (no sudo apt install). docker-compose.yml makes the process easier to start.

### Why can't I install things inside the container, why do I have to use the Dockerfile?

When you install things inside the container without editing the Dockerfile, the environment is no longer reproducible! Thus the purpose of using this setup is defeated and results collected inside your container may be harder to verify.

## GET STARTED 

### Requirements:

- Docker
- Git 
- Vizard

### Use:

Run these commands:

#### To build the container:

>docker compose up -d <br>

#### To enter the container: 

>docker compose exec adapt-payload /bin/bash <br>

#### To exit the container (inside the container):

>basilisk@e174282bfd1a:/workspace$ exit <br>

#### To force rebuild:

>docker compose up -d --force-recreate <br>

### Inside the container:

Keep everything in /workspace! that directory is the only directory linked between the container and your computer. Anything not inside of /workspace or a subdirectory of it will not be accessible by teammates!

