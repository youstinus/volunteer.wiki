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