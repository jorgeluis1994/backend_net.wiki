* Primer paso ver la version de net **dotnet --version**
* Generar la app web api **dotnet new webapi -n NombreDeTuAPI**
* crear un git ignore** https://github.com/github/gitignore/blob/main/VisualStudio.gitignore**
* ejecutar app **dotnet run**
*instalar dapper para consultar a la base de datos ORM **dotnet add package Dapper**

creacion de una table de ejemplo para manipulacion de data * 
 CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
 );



