Welcome to the local_environment wiki!


> ask somebody what is the SOLR_USER and SOLR_PASS
>  then




   ```export SOLR_USER=""`
      `export SOLR_PASS=""```


Docker for Raspberry PI:
https://docs.docker.com/engine/install/debian/

`sudo usermod -aG docker $USER`

`docker network create --subnet=172.18.0.0/16 mynetwork`

`git clone https://github.com/peviitor-ro/search-engine.git /home/$USER/peviitor/search-engine`

`cd /home/$USER/peviitor/search-engine`

`docker build -t fe:latest .`

`docker run --name deploy_fe --network mynetwork --ip 172.18.0.13 --rm  -v /home/$USER/peviitor/build:/app/build fe:latest npm run build:local`


`git clone https://github.com/peviitor-ro/api.git /home/$USER/peviitor/api`

`cp -r /home/$USER/peviitor/api /home/$USER/peviitor/build`

`docker run --name apache-container --restart=unless-stopped --network mynetwork --ip 172.18.0.11 -d -p 8080:80 -v /home/$USER/peviitor/build:/var/www/html sebiboga/php-apache:arm64`

`sudo chmod -R 777 /home/$USER/peviitor`

`git clone https://github.com/peviitor-ro/solr.git /home/$USER/peviitor/solr`

`docker run --name solr-container --restart=unless-stopped --network mynetwork --ip 172.18.0.10 -d -p 8983:8983  -v /home/$USER/peviitor/solr/core/data:/var/solr/data solr:latest`



`docker run --name solr-curl-container --network mynetwork --ip 172.18.0.14 --rm alexstefan1702/solr-curl-update`
