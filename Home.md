download and install postgres admin tool https://www.pgadmin.org/download/. and configure user with username 'postgres' and password 'Pass.word1'. Create database called 'HrManager' in postgres admin tool.

clone and deploy code. this can either be done using spring-boot run command or by following steps in the 'docker read me.txt'.

when code is deployed you can view the API documentation by calling the URL http://localhost:8081/swagger-ui.html. 

Due to authentication setup only the authentication controller calls can be executed in swagger UI. To test other controllers install postman and use swaggerUi as a reference to know what paramters have to be passed in, use JWT token generated at this URL when making API calls in postman http://localhost:8081/swagger-ui.html#!/authentication-controller/authenticateUserUsingPOST.

https://www.getpostman.com/apps



