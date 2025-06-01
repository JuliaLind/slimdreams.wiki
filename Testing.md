# Testing  

Report from latest user-testing available here: [https://github.com/JuliaLind/slimdreams/wiki/Testrapport-%E2%80%90-anv%C3%A4ndartest-2025%E2%80%9006%E2%80%9001](https://github.com/JuliaLind/slimdreams/wiki/Testrapport-%E2%80%90-anv%C3%A4ndartest-2025%E2%80%9006%E2%80%9001)  

Report from latest runs of automated tests available here: [https://github.com/JuliaLind/slimdreams/wiki/Testrapport-inf%C3%B6r-slutleverans](https://github.com/JuliaLind/slimdreams/wiki/Testrapport-inf%C3%B6r-slutleverans)  

## Automated tests    

First make sure you have cloned the master-repo recursively ```git clone --recurse-submodules https://github.com/JuliaLind/slimdreams``` and installed the neccessary dependencies + created the neccessary .env files and keys by running ```bash init.bash```.  

Now you are ready for testing. You can run all the tests from the master repo with 

1. ```bash start.bash``` (docker containers with databases must be running for scenario tests; backend servers must be running for e2e tests)   
2. ```bash test.bash```  
3. ```bash stop.bash``` (stop the containers after testing if you don't want to explore system manually)

### Auth-server 

The tests are in: [https://github.com/JuliaLind/1dv613-auth-server/tree/main/test](https://github.com/JuliaLind/1dv613-auth-server/tree/main/test)  

Enter the auth-server directory: ``` cd auth-server```  
Run unit-tests: ```npm run test:unit```  
Run scenario-tests: ```npm run test:scen``` 

### Data-server

The tests are in: [https://github.com/JuliaLind/1dv613-data-server/tree/main/test](https://github.com/JuliaLind/1dv613-data-server/tree/main/test)  

Enter the data-server directory: ``` cd data-server```   
Run unit-tests: ```npm run test:unit```   
Run integration-tests: ```npm run test:int``` (only 1 test available in this category)  
Run scenario-tests: ```npm run test:scen```  

### Web-server  


End to end tests are in:  

[https://github.com/JuliaLind/1dv613-web-server/tree/main/cypress/e2e ](https://github.com/JuliaLind/1dv613-web-server/tree/main/cypress/e2e ) 

Custom global commands for e2e tests are in [https://github.com/JuliaLind/1dv613-web-server/tree/main/cypress/support](https://github.com/JuliaLind/1dv613-web-server/tree/main/cypress/support)  

Unit-tests are in: 
1. [https://github.com/JuliaLind/1dv613-web-server/tree/main/src/services/__tests__](https://github.com/JuliaLind/1dv613-web-server/tree/main/src/services/__tests__)    
2. [https://github.com/JuliaLind/1dv613-web-server/tree/main/src/helpers/__tests__](https://github.com/JuliaLind/1dv613-web-server/tree/main/src/helpers/__tests__)   

Component tests are in:  

[https://github.com/JuliaLind/1dv613-web-server/tree/main/src/components/__tests__](https://github.com/JuliaLind/1dv613-web-server/tree/main/src/components/__tests__)    

  

Enter the web-server directory: ``` cd web-server```   
Run unit-tests + component-tests: ```npm run test:unit```   
Run e2e tests in headless mode (no GUI, runs previous of the built version): ```npm run test:e2e```  
Run e2e tests with Cypress GUI (useful for debugging and visual checks): ```npm run test:e2e:dev```  

## Manual tests  

Instruciton for manual tests of a few of the requirements are available here:   
[https://github.com/JuliaLind/slimdreams/tree/main/manual-tests](https://github.com/JuliaLind/slimdreams/tree/main/manual-tests)  

Note that the manual tests include url to the old production server. When testing, you shoudl replace https://cscloud6-36.lnu.se](https://cscloud6-36.lnu.se with https://julia-lnu.duckdns.org  



