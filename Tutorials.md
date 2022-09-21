# How to run the Microservice-Authentication

Hello, Friends! I shall show you how to run the microservice-authentication

**WARNING: PLEASE MAKE SURE THAT YOU HAVE AT LEAST 3GB of Free Space. THE CONTAINER IS BIG!
AS A RESULT YOUR PC MIGHT SLOW DOWN OR CRASH IF YOU DON'T HAVE ENOUGH SPACE. YOU HAVE BEEN 
WARNED.**

* Run/type **"yarn prisma migrate reset"** (without the quotation marks). This is Database_v5. YOU WILL LOOSE ALL DATA

* Open the terminal inside the root folder **"Microservice-Authentication"**. In VS Code, right click the folder **Microservice-Authentication** and scroll down where it shall say, "Open integrated terminal"

* Inside **MicroService-Authentication**, run **yarn install**

* simple type **"docker-compose up -d"** (without quotation marks). This will transfer the nestjs and postgres image to the container: **microservice-authentication.** Open Docker Desktop to view the container.

* **authentication** is the postgres Database.

* **api-authentication-1** is the microservice i.e a nest application

* That's it. Run the application (nx serve) and see what happens

# Migrating the Database inside the container

* Open Docker Desktop.

* Expand the container **microservice-authentication.**

* Hover over **api-authentication-1** container, and click on a square icon named **Open in Terminal**

* Run/type **yarn prisma migrate dev**. This will transfer the schema to the database running in **authentication** container.

# How to view the database in the container.

* Open Docker Desktop.

* Expand the container **microservice-authentication.**

* Hover over **authentication** container, and click on a square icon named **Open in Terminal**

* In the terminal, type **psql -h localhost -p 5432 -U icreatesoftware authentication**

* **authentication=#** tells you, you are in the Database.

* Now you can perform those queries we learned in COS221 e.g **SELECT * from user_details;** **(With the ";". It's important!)** will show you all the data in the database.

# How to delete from the authentication_db

* e.g DELETE FROM user_details WHERE username='jezza@gmail.com';

jezza@gmail.com is a valid email address.




