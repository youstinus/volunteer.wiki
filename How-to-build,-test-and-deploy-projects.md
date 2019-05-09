## How to use docker   

### Preparation
Install docker, docker-compose, configure docker-compose.yml and separate Dockerfile files
### Build docker images   
`docker-compose build`   
### Run docker containers   
`docker-compose up`

***

# How to run separate docker projects  

### ./server/WebAPI/Dockerfile
```
FROM microsoft/dotnet:2.1-aspnetcore-runtime
WORKDIR /app
COPY ./bin/Docker .
ENV ASPNETCORE_ENVIRONMENT docker
CMD ASPNETCORE_URLS=http://*:$PORT dotnet WebAPI.dll
```

### Build project from ./server  
```
dotnet build
dotnet test
dotnet publish ./WebAPI -c Release -o ./bin/Docker
```
### Build WebApi from path /server/WebAPI/  
`docker build`  
### Run docker image:  
`docker run -p 80:80 <imageid>`  

***

### Build Ionic 4 Framework from path /ionic-ui/   
`docker build`   
### Run docker image:   
`docker run -p 8100:8100 <imageid>`   

***

# Docker commands to maintain images and containers   

### Check running containers:   
`docker ps`   
### Check all containers:   
`docker ps -a`   
### Stop container:   
`docker stop <containerid>`   
### Start existing container:   
`docker start <containerid>`   


# Ionic 4 Framework using angular


### Build
`ionic cordova add android`  
`ionic cordova build android --prod --release`  
`ng build --prod --base-href .`  
`ionic cordova build browser --prod --release`  
`ionic serve`  