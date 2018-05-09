Welcome to the shoe-tube wiki!

Steps to run

1) Create Docker Network
* docker network create shoe-net

1) Spin up MySQL database 
* docker run --detach --network=shoe-net --name=shoe-mysql --env="MYSQL_ROOT_PASSWORD=password" mysql:5.7

2) Build container from source.  CD into root shoe-tube directory and issue following command. 
* docker image build --tag shoesobjects/shoe-tube:1.0 .

3) Start up container and map container port 80 to host port 8080
* docker run --detach --network=shoe-net --name=my-shoe-tube --publish 8080:80 shoesobjects/shoe-tube:1.0

4) Browse to http://localhost:8080/ & http://localhost:8080/encoder to configure  
* When configuring, use my-shoe-mysql for the db host.  