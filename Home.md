Welcome to the local_environment wiki!

Docker for Raspberry PI:
https://docs.docker.com/engine/install/debian/

`sudo usermod -aG docker $USER`

`docker network create --subnet=172.18.0.0/16 mynetwork`

`git clone https://github.com/peviitor-ro/search-engine.git /home/$USER/peviitor/search-engine`

`cd /home/$USER/peviitor/search-engine`

docker build -t fe:latest .

