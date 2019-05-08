### Using Travis-CI with projects

Travis.yml can be found inside root directory  

### Base configurations
Define what branches to build:  

`branches:<br />
  only:<br />
  ~- deploy<br />
  ~- /^v.*$/`   
 

Using branches only: deploy and git tags that match v letter and any symbols example: v1.0  

Defined main language:  
`language: node_js`  

Defined NodeJS version:  
`node_js:  
    - "10.9.0"`  

Defined `sudo: false`  

Define notifications:  
`
notifications:   
  email:   
    on_success: always   
    on_failure: never   
`

Defined matrix for building separately back-end, front-end for web, android and ios.  

### .NET Core WebAPI build pipeline

