Welcome to the shoe-tube wiki!

Steps to run

1) Spin up MySQL database 
* docker run --detach --name=shoe-sql --env="MYSQL_ROOT_PASSWORD=password" --publish 6603:3306 mysql:5.7

2) Build container from source.  CD into root shoe-tube directory and issue following command. 
* docker image build --tag shoesobjects/shoe-tube:1.0 .

3) Start up container and map container port 80 to host port 8080
* docker run --name=my-shoe-tube --publish 8080:80 shoesobjects/shoe-tube:1.0

4) Browse to http://localhost:8080/YouPHPTube & http://localhost:8080/YouPHPTube-Encoder to configure  
* When configuring, use host.docker.internal for the db host.  I also used port 6603 for MySQL in case you already had it installed.   