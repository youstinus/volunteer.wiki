#### How to use docker   

Preparation:   
Install docker, docker-compose, configure docker-compose.yml and separate Dockerfile files
Build docker images with docker-compose:   
`docker-compose build`   
Or build image with extra parameter (see scripts directory):   
`docker build`   
Run docker containers   
`docker-compose up`   
Or run docker containers separately:   
`docker run <IMAGE_TAG>`   
Stop docker container with:   
`docker stop <IMAGE_TAG>`   
And start again docker image with:   
`docker start`   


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


# Signing APKs
### Generate keystore
`keytool -genkey -v -keystore key.keystore -alias alias -keyalg RSA -keysize 2048 -validity 10000`
### Sign APK
`jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA256 -keystore key.keystore app-release-unsigned.apk alias -storepass pass`
### Pack APK
`%LocalAppData%\Android\Sdk\build-tools\28.0.3\zipalign -v 4 app-release-unsigned.apk app-release-signed.apk`
### Verify APK
`%LocalAppData%\Android\Sdk\build-tools\28.0.3\apksigner verify app-release-signed.apk`




# How to use swagger with bearer token and all endpoints

## Login
POST to api/users/login`{"username":"test","password":"test"}`  
Returns `{"token":"<bearer-token>"}`  
Copy `<bearer-token>` value  
Press authenticate button at the top  
Paste token value like that: `Bearer <bearer-token>`  
Use all api while authenticated





# .NET Core RESTful Web API services  
## Entity Framework with migrations from models  

## Prepare MSSQL server database  
Download and install MSSQL Express database (remember connections at the end of installation)  
Download SSMS (Microsoft SQL Server Management Studio)  
Connect to database using SSMS by providing server name  

## Prepare back-end service  
Open appsettings.json and edit connection string to match your current database   
Restore NuGet packages (right click on solution)   
Build solution   
Open NuGet package manager console (Tools -> NuGet package manager -> package manager console)   
Type commands:   
`add-migration`   
Enter name, example: (Name: Initial)   
`update-database`   
If there were no errors, check SSMS if new database was created.   
Run WebAPI projects with IIS Express   
Browser should open with swagger on url:   
`https://localhost:44300/swagger`   
   





## Login
`heroku container:login`  
`heroku login`  
`docker login`  

## Deploy server to heroku  
`cd ./server/WebAPI`  
`dotnet publish -c Release`  
`cd bin/release/netcoreapp2.1/publish`  
`docker build -t registry.heroku.com/<app-name>/web .`  
`heroku create`  
`heroku container:push web -a <app-name>`  
`heroku container:release web -a <app-name>`  

## Continuous deployment 
### Use `Server.bat` or type
`cd ./server/WebAPI`  
`dotnet publish -c Release`  
`cd bin/release/netcoreapp2.1/publish`  
`docker build -t registry.heroku.com/<app-name>/web .`  
`heroku container:push web -a <app-name>`  
`heroku container:release web -a <app-name>`  