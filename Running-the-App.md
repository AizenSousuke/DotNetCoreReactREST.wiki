You can either use the link:

[Online (Frontend Only)](https://blog-zeta-smoky.now.sh/)

or run it yourself locally (with Backend) using the following instructions:
* Make sure Visual Studio 2019 is running and you have node installed
* In its terminal, run the following commands:
```
cd ClientApp
npm install
cd ..
dotnet restore
update-database // Make sure ef core framework is installed
dotnet run
```
* Go to https://localhost:5001 to see the app

For backend API testing, you can use Postman and hit them from */api/<resource>

Swagger: [https://localhost:5001/swagger](https://localhost:5001/swagger)