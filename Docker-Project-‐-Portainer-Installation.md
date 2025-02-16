For my docker project, I installed Portainer, a service that allows you to manage docker installations more efficiently. 
This project needs a custom compose.yaml file and docker installed on a system. 
# Instructions
to start, create a composition.yaml file and input the following code
services:
  portainer:
    image: portainer/portainer-ce:alpine
    container_name: portainer
    command: -H unix:///var/run/docker.sock
    ports:
      - "9000:9000"
    volumes:
      - "/var/run/docker.sock:/var/run/docker.sock"
      - "portainer_data:/data"
    restart: always
***


volumes:
  portainer_data:
***


volumes:
  portainer_data:
make sure all the spacing and content is correct. there must be no errors

Next, run: 
$ docker compose up -d
check that the service is up using `docker ps` and then go to `HTTP://docker01-yourname:9000` to access portainer
Create an account, and you will be all set!
The installation process for portainer is not too complicated, but it provides good tools for monitoring docker projects. i can see it being beneficial for vms with multiple installations on different ports or multiple versions. 
