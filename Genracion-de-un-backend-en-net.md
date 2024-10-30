Guía para Crear una API Web con .NET
Para comenzar a crear una API Web con .NET, sigue estos pasos:

1. Verificar la Versión de .NET: Asegúrate de que tienes .NET instalado en tu sistema ejecutando el siguiente comando:

bash
Copiar código
dotnet --version
Generar una Nueva Aplicación Web API: Crea un nuevo proyecto de API web con el siguiente comando, reemplazando NombreDeTuAPI con el nombre deseado para tu aplicación:

bash
Copiar código
dotnet new webapi -n NombreDeTuAPI
Crear un Archivo .gitignore: Es recomendable excluir archivos innecesarios del control de versiones. Puedes utilizar una plantilla para Visual Studio. Crea un archivo .gitignore en la raíz de tu proyecto con el siguiente contenido: [Plantilla Visual Studio .gitignore](https://github.com/github/gitignore/blob/main/VisualStudio.gitignore)

Ejecutar la Aplicación: Para iniciar tu aplicación, navega al directorio de tu proyecto y ejecuta:

bash
Copiar código
dotnet run
Instalar Dapper: Para consultar a la base de datos utilizando Dapper como ORM, instala el paquete con el siguiente comando:

bash
Copiar código
dotnet add package Dapper
Creación de una Tabla de Ejemplo: A continuación, se presenta un script SQL para crear una tabla de ejemplo llamada users, que puedes utilizar para manipular datos en tu base de datos:

sql
Copiar código
CREATE TABLE users (
    user_id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);